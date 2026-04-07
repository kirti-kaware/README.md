Part 1: Code Review & Debugging
Issues Identified
No input validation → API crash possible
SKU not unique → duplicate products
No transaction handling → inconsistent data
Product wrongly tied to one warehouse
No error handling → server crash
Price stored as float → precision issues
Fixed Code
from decimal import Decimal

@app.route('/api/products', methods=['POST'])
def create_product():
    data = request.json

    try:
        if 'name' not in data or 'sku' not in data or 'price' not in data:
            return {"error": "Missing fields"}, 400

        price = Decimal(str(data['price']))

        existing = Product.query.filter_by(sku=data['sku']).first()
        if existing:
            return {"error": "SKU exists"}, 409

        product = Product(name=data['name'], sku=data['sku'], price=price)
        db.session.add(product)
        db.session.flush()

        if 'warehouse_id' in data and 'initial_quantity' in data:
            inventory = Inventory(
                product_id=product.id,
                warehouse_id=data['warehouse_id'],
                quantity=data['initial_quantity']
            )
            db.session.add(inventory)

        db.session.commit()
        return {"message": "Product created", "product_id": product.id}, 201

    except Exception as e:
        db.session.rollback()
        return {"error": str(e)}, 500 




Part 2: Database Design

Companies(id, name)
Warehouses(id, company_id, name)
Products(id, company_id, name, sku UNIQUE, price)
Inventory(product_id, warehouse_id, quantity)
Suppliers(id, name, email)
Product_Suppliers(product_id, supplier_id)





Part 3: Low Stock API
Endpoint

GET /api/companies/{company_id}/alerts/low-stock

Sample Response
{
  "alerts": [
    {
      "product_id": 1,
      "product_name": "Widget",
      "sku": "WID-001",
      "current_stock": 5,
      "threshold": 20
    }
  ],
  "total_alerts": 1
}

commite message
Added StockFlow project
