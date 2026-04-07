# Bynry-Assignment

https://docs.google.com/document/d/1-j-T7iouEQBXA-4ofLYRCPCmA0ki5wLpdlYm-vHrzKY/edit?usp=sharing
AKSHAY AJAY DHAKE
Part 1: Code Review & Debugging
What's wrong with the code:
Double Commit Bug (Transaction Issue): The code calls db.session.commit() twice. If the product saves fine, but the inventory save fails right after (like a DB timeout), we end up with a ghost product that has zero inventory records. It'll mess up the UI later.
No Error Handling: It’s pulling data straight out of the dictionary (data['sku']). If the frontend forgets to send a SKU, the server throws a KeyError and crashes with a 500 error instead of just telling the client "Hey, you forgot the SKU."
Warehouse ID on the Product Table: The prompt says products can be in multiple warehouses, but the code saves warehouse_id directly on the Product. That means if we want the same product in a second warehouse, we’d have to create a duplicate product, which breaks the unique SKU rule.
No SKU Uniqueness Check: It blindly inserts the SKU. If it already exists, the DB will likely throw a fatal integrity error.
How I'd fix it:
Python
@app.route('/api/products', methods=['POST'])
def create_product():
    data = request.json
    
    # 1. Quick check to make sure we got all the required fields
    required = ['name', 'sku', 'price', 'warehouse_id', 'initial_quantity']
    for req in required:
        if req not in data:
            return {"error": f"Missing {req}"}, 400
            
    # 2. Make sure the SKU isn't already taken
    if Product.query.filter_by(sku=data['sku']).first():
        return {"error": "SKU already exists"}, 409

    try:
        # 3. Create the product (warehouse_id doesn't belong here anymore)
        product = Product(
            name=data['name'],
            sku=data['sku'],
            price=float(data['price'])
        )
        
        db.session.add(product)
        db.session.flush()  # Gets the new product.id without locking in the commit yet
        
        # 4. Create the inventory link
        inventory = Inventory(
            product_id=product.id,
            warehouse_id=data['warehouse_id'],
            quantity=int(data['initial_quantity'])
        )
        
        db.session.add(inventory)
        
        # 5. Commit both at the same time. If one fails, neither saves.
        db.session.commit()
        
        return {"message": "Success", "product_id": product.id}, 201

    except Exception as e:
        db.session.rollback()  # Super important so we don't get partial data
        print(f"Error creating product: {e}") # Would use a real logger in production
        return {"error": "Server error while saving"}, 500


Part 2: Database Design
For the DB, I went with a relational approach (Postgres style) since we have clear relationships between companies, products, and warehouses.
The Schema:
Companies: id (PK), name
Warehouses: id (PK), company_id (FK), name, location
Suppliers: id (PK), name, contact_email
Products: id (PK), company_id (FK), supplier_id (FK), name, sku (UNIQUE), price (DECIMAL)
Inventory: id (PK), product_id (FK), warehouse_id (FK), current_qty (INT)
InventoryLogs: id (PK), inventory_id (FK), qty_change (INT), created_at (TIMESTAMP) (This tracks all the ins and outs)
Bundles: bundle_product_id (FK), component_product_id (FK), qty_needed (INT)
Questions I'd ask the Product Team:
Suppliers: Can one product be bought from multiple different suppliers? My schema right now assumes one main supplier per product.
Bundles: Are "bundles" pre-packed in boxes sitting in the warehouse (so they need their own inventory count), or do we just group them digitally when a customer hits checkout?
Low Stock Rule: Is "low stock" based on the total across all warehouses combined, or do we alert per individual warehouse?
Design Choices: I separated Inventory from Products using a junction table setup. I also added an InventoryLogs table. Instead of just updating a number, keeping a log of every change is a lifesaver when you need to figure out where missing stock went.

Design Trade-offs & Scaling: I went with a highly normalized relational structure because inventory needs strict ACID compliance (we can't afford ghost writes or dirty reads when dealing with stock). However, the trade-off is that calculating the total stock for a 'Bundle' requires some heavy JOINs. If the platform scales to millions of transactions, hitting the DB for every single stock check will bottleneck. Down the line, we'd likely need to denormalize the current_qty or throw a caching layer like Redis in front of the read-heavy API calls.

Part 3: API Implementation
Assumptions I had to make:
I'm assuming we have a helper function has_recent_sales(product_id) to check for activity, otherwise the SQL for time-series sales checks would get way too messy for one endpoint.
I'm assuming we have some sort of config dictionary for the different thresholds based on product categories.



API Trade-offs & Edge Cases: "The outerjoin on suppliers is a safe fallback so the endpoint doesn't crash if a product is missing a supplier. The biggest trade-off here is calculating the days_until_stockout on the fly during the GET request. It works for an MVP, but if a company has 10,000 low-stock alerts, this endpoint will drag. A more production-ready approach would be to calculate that velocity metric using a nightly background worker (like Celery) and just store the integer in the database, making this endpoint a simple read."
The Code:
Python
@app.route('/api/companies/<int:company_id>/alerts/low-stock', methods=['GET'])
def get_low_stock_alerts(company_id):
    try:
        # Hardcoding the rules here for now, usually this would be in a DB table
        THRESHOLDS = {
            'electronics': 20,
            'perishables': 50,
            'default': 15
        }
        
        alerts = []
        
        # We need to join all these tables to get the full picture.
        # Filtering strictly by company_id so users can't snoop on other companies.
        records = db.session.query(Inventory, Product, Warehouse, Supplier)\
            .join(Product, Inventory.product_id == Product.id)\
            .join(Warehouse, Inventory.warehouse_id == Warehouse.id)\
            .outerjoin(Supplier, Product.supplier_id == Supplier.id)\
            .filter(Warehouse.company_id == company_id)\
            .all()
            
        for inv, prod, wh, supp in records:
            
            # Figure out which threshold to use
            limit = THRESHOLDS.get(prod.type, THRESHOLDS['default'])
            
            # Check the business logic: is it actually low, and is it still selling?
            if inv.current_qty <= limit and has_recent_sales(prod.id):
                
                alerts.append({
                    "product_id": prod.id,
                    "product_name": prod.name,
                    "sku": prod.sku,
                    "warehouse_name": wh.name,
                    "current_stock": inv.current_qty,
                    "threshold": limit,
                    # Dummy calculation for now, would need a real velocity formula
                    "days_until_stockout": calculate_days_left(inv.current_qty, prod.id), 
                    "supplier": {
                        "name": supp.name if supp else "No Supplier",
                        "email": supp.contact_email if supp else None
                    }
                })
                
        return jsonify({
            "alerts": alerts,
            "total_alerts": len(alerts)
        }), 200
        
    except Exception as e:
        print(f"Failed to fetch alerts: {e}")
        return jsonify({"error": "Internal server error"}), 500

Edge Cases & Approach:
The Outer Join: I used .outerjoin for the supplier. If a product hasn't been linked to a supplier yet, I don't want the whole query to break. It'll just return None safely.
Security: I strictly filtered by Warehouse.company_id == company_id. In a SaaS app, accidentally leaking another company's data is the worst thing that can happen.
Performance: If a company gets huge and has 10,000 low-stock items, this loop might get a bit slow. Down the line, we'd definitely need to add pagination (?page=1&limit=50).

