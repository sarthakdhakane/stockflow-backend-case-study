Part 1: Code Review & Debugging (30 minutes)
A previous intern wrote this API endpoint for adding new products. Something is wrong - the code compiles but doesn't work as expected in production.
@app.route('/api/products', methods=['POST'])
def create_product():
data = request.json

    # Create new product
    product = Product(
        name=data['name'],
        sku=data['sku'],
        price=data['price'],
        warehouse_id=data['warehouse_id']
    )
    
    db.session.add(product)
    db.session.commit()
    
    # Update inventory count
    inventory = Inventory(
        product_id=product.id,
        warehouse_id=data['warehouse_id'],
        quantity=data['initial_quantity']
    )
    
    db.session.add(inventory)
    db.session.commit()
    
    return {"message": "Product created", "product_id": product.id}

Your Tasks:
Identify Issues: List all problems you see with this code (technical and business logic)
List of Problems:
i. There is no check whether the SKU already exists.
ii. Product is tightly coupled to a single warehouse.
iii. No Decimal price handling.
iv. No transaction handling.
v. Optional fields not handled.
vi. Warehouse existence is not validated.
Explain Impact: For each issue, explain what could go wrong in production
Real-World Impact:
i. SKU not unique                           Duplicate products → wrong orders & billing
ii. Product tied to warehouse         Cannot track same product across warehouses
iii. Float prices                                Rounding errors → financial loss
iv. Multiple commits                        Partial data saved → broken inventory
v. No validation                               App crashes due to bad input
Provide Fixes: Write the corrected version with explanations
Correct code with explanation:
from decimal import Decimal
from flask import request, jsonify
from sqlalchemy.exc import IntegrityError

@app.route('/api/products', methods=['POST'])
def create_product():
data = request.json

    # ---- 1. Validate required fields ----
    required_fields = ['name', 'sku', 'price']
    for field in required_fields:
        if field not in data:
            return jsonify({"error": f"{field} is required"}), 400

    try:
        price = Decimal(str(data['price']))
        if price < 0:
            return jsonify({"error": "Price cannot be negative"}), 400
    except:
        return jsonify({"error": "Invalid price format"}), 400

    try:
        # ---- 2. Create product (NO warehouse_id here) ----
        product = Product(
            name=data['name'],
            sku=data['sku'],
            price=price
        )
        db.session.add(product)
        db.session.flush()  # get product.id without committing

        # ---- 3. Create inventory if warehouse info provided ----
        if 'warehouse_id' in data:
            warehouse = Warehouse.query.get(data['warehouse_id'])
            if not warehouse:
                return jsonify({"error": "Invalid warehouse_id"}), 400

            quantity = data.get('initial_quantity', 0)
            if quantity < 0:
                return jsonify({"error": "Quantity cannot be negative"}), 400

            inventory = Inventory(
                product_id=product.id,
                warehouse_id=warehouse.id,
                quantity=quantity
            )
            db.session.add(inventory)

        # ---- 4. Commit everything atomically ----
        db.session.commit()

        return jsonify({
            "message": "Product created successfully",
            "product_id": product.id
        }), 201

    except IntegrityError:
        db.session.rollback()
        return jsonify({"error": "SKU already exists"}), 409

    except Exception as e:
        db.session.rollback()
        return jsonify({"error": str(e)}), 500

Additional Context (you may need to ask for more):
Products can exist in multiple warehouses
SKUs must be unique across the platform
Price can be decimal values
Some fields might be optional
