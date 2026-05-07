# Thrift & Handmade Store System – ER Diagram

## Entities

### Customers
- Stores customer account details including name, email, phone number, and login credentials.

### Orders
- Maintains customer order information including order status, total amount, and timestamps.

### Order_Items
- Stores products included in each order along with quantity and purchase price.

### Payments
- Records payment details for orders including payment method, payment status, and payment date.

### Shipment
- Tracks shipment and delivery details for customer orders.

### Product
- Stores general product information including product name, description, price, type, and category.

### Inventory
- Maintains stock availability for products.

### Categories
- Defines product categories for organizing products within the system.

### Thrift_Products
- Stores thrift-specific product details such as condition, vintage status, and source location.

### Handmade_Products
- Stores handmade product information including material, production time, and customization options.

---

# Short Explanation

This ER diagram models a Thrift & Handmade Store System designed to manage customer orders, inventory, product categories, shipments, and payments efficiently.

Customers can browse and purchase products from different categories. Each order contains multiple order items linked to inventory records, allowing accurate stock management.

Products are categorized into general product types and can additionally belong to either thrift products or handmade products. Thrift products store details such as condition and vintage status, while handmade products include customization and material information.

The system also tracks payments and shipment details to ensure smooth order processing and delivery management.

Overall, the design supports customer management, product inventory, order processing, payment tracking, shipment handling, and specialized product management in a scalable and organized manner.