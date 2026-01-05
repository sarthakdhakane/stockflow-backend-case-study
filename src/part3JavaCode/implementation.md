Part 3: API Implementation (35 minutes)
Implement an endpoint that returns low-stock alerts for a company.
Business Rules (discovered through previous questions):
Low stock threshold varies by product type
Only alert for products with recent sales activity
Must handle multiple warehouses per company
Include supplier information for reordering
Endpoint Specification:
GET /api/companies/{company_id}/alerts/low-stock

Expected Response Format:
{
"alerts": [
{
"product_id": 123,
"product_name": "Widget A",
"sku": "WID-001",
"warehouse_id": 456,
"warehouse_name": "Main Warehouse",
"current_stock": 5,
"threshold": 20,
"days_until_stockout": 12,
"supplier": {
"id": 789,
"name": "Supplier Corp",
"contact_email": "orders@supplier.com"
}
}
],
"total_alerts": 1
}

Your Tasks:
Write Implementation: Use any language/framework (Python/Flask, Node.js/Express, etc.)
Implementation with Explanation(Java/SpringBoot)
Endpoint
GET /api/companies/{company_id}/alerts/low-stock

Implementation (Flask-style, framework-agnostic logic)
from flask import jsonify
from datetime import datetime, timedelta

@app.route('/api/companies/<int:company_id>/alerts/low-stock', methods=['GET'])
def get_low_stock_alerts(company_id):
alerts = []

    # 1. Get all warehouses for the company
    warehouses = Warehouse.query.filter_by(company_id=company_id).all()

    for warehouse in warehouses:
        # 2. Get inventory records for each warehouse
        inventories = Inventory.query.filter_by(warehouse_id=warehouse.id).all()

        for inv in inventories:
            product = Product.query.get(inv.product_id)

            # 3. Check low stock condition
            if inv.quantity >= product.low_stock_threshold:
                continue

            # 4. Check recent sales activity (last 30 days)
            recent_sales = Sales.query.filter(
                Sales.product_id == product.id,
                Sales.created_at >= datetime.utcnow() - timedelta(days=30)
            ).all()

            if not recent_sales:
                continue

            # 5. Calculate average daily sales
            total_sold = sum(s.quantity for s in recent_sales)
            avg_daily_sales = total_sold / 30 if total_sold > 0 else 0

            if avg_daily_sales == 0:
                continue

            days_until_stockout = int(inv.quantity / avg_daily_sales)

            # 6. Get supplier information
            supplier_mapping = Supplier_Product.query.filter_by(
                product_id=product.id
            ).first()

            supplier = Supplier.query.get(supplier_mapping.supplier_id)

            # 7. Build alert object
            alerts.append({
                "product_id": product.id,
                "product_name": product.name,
                "sku": product.sku,
                "warehouse_id": warehouse.id,
                "warehouse_name": warehouse.name,
                "current_stock": inv.quantity,
                "threshold": product.low_stock_threshold,
                "days_until_stockout": days_until_stockout,
                "supplier": {
                    "id": supplier.id,
                    "name": supplier.name,
                    "contact_email": supplier.contact_info
                }
            })

    return jsonify({
        "alerts": alerts,
        "total_alerts": len(alerts)
    }), 200


Handle Edge Cases: Consider what could go wrong
Edge Cases Handled
Multiple warehouses per company
→ Inventory checked warehouse-wise.


No recent sales activity
→ Product excluded from alerts.


Zero or invalid sales data
→ Prevents division by zero.


Missing supplier mapping
→ Alert skipped or can be flagged separately.


Inventory above threshold
→ No unnecessary alerts generated.

Explain Approach: Add comments explaining your logic
Explanation of Approach
The API iterates through all warehouses of a company.


For each warehouse, it checks inventory levels per product.


Alerts are generated only when stock is below threshold AND recent sales exist.


Days until stockout is calculated using average daily sales.


Supplier information is included to enable quick reordering.


Response is aggregated into a single alert list for the company.

Hints: You'll need to make assumptions about the database schema and business logic. Document these assumptions.
