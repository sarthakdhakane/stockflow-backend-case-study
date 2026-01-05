Part 2: Database Design (25 minutes)
Based on the requirements below, design a database schema. Note: These requirements are intentionally incomplete - you should identify what's missing.
Given Requirements:
Companies can have multiple warehouses
Products can be stored in multiple warehouses with different quantities
Track when inventory levels change
Suppliers provide products to companies
Some products might be "bundles" containing other products
Your Tasks:
Design Schema: Create tables with columns, data types, and relationships
Core Entities Overview:
Company
Werehouse
Product
Inventory
Inventory Audit/History
Supplier
Supplier-Product Mapping
Product Bundle Mapping
Tables & Relationships:
i. Company
Company (
id BIGINT PRIMARY KEY,
name VARCHAR(255) NOT NULL,
created_at TIMESTAMP
)
Relationship
i. One Company → Many Warehouses
ii. One Company → Many Suppliers

ii. Werehouse
Warehouse (
id BIGINT PRIMARY KEY,
company_id BIGINT NOT NULL,
name VARCHAR(255),
location VARCHAR(255),
created_at TIMESTAMP,
FOREIGN KEY (company_id) REFERENCES Company(id)
)
iii. Product
Product (
id BIGINT PRIMARY KEY,
company_id BIGINT NOT NULL,
name VARCHAR(255) NOT NULL,
sku VARCHAR(100) NOT NULL UNIQUE,
price DECIMAL(10,2),
is_bundle BOOLEAN DEFAULT FALSE,
created_at TIMESTAMP,
FOREIGN KEY (company_id) REFERENCES Company(id)
)
iv. Inventory
Inventory (
id BIGINT PRIMARY KEY,
product_id BIGINT NOT NULL,
warehouse_id BIGINT NOT NULL,
quantity INT NOT NULL DEFAULT 0,
updated_at TIMESTAMP,
UNIQUE (product_id, warehouse_id),
FOREIGN KEY (product_id) REFERENCES Product(id),
FOREIGN KEY (warehouse_id) REFERENCES Warehouse(id)
)
v. Inventory_History
Inventory_History (
id BIGINT PRIMARY KEY,
product_id BIGINT,
warehouse_id BIGINT,
old_quantity INT,
new_quantity INT,
change_reason VARCHAR(255),
changed_at TIMESTAMP,
FOREIGN KEY (product_id) REFERENCES Product(id),
FOREIGN KEY (warehouse_id) REFERENCES Warehouse(id)
)
vi. Supplier
Supplier (
id BIGINT PRIMARY KEY,
company_id BIGINT NOT NULL,
name VARCHAR(255),
contact_info VARCHAR(255),
created_at TIMESTAMP,
FOREIGN KEY (company_id) REFERENCES Company(id)
)
vii. Supplier_Product
Supplier_Product (
supplier_id BIGINT,
product_id BIGINT,
supply_price DECIMAL(10,2),
PRIMARY KEY (supplier_id, product_id),
FOREIGN KEY (supplier_id) REFERENCES Supplier(id),
FOREIGN KEY (product_id) REFERENCES Product(id)
)
viii. Product_Bundel
Product_Bundle (
bundle_id BIGINT,
child_product_id BIGINT,
quantity INT NOT NULL,
PRIMARY KEY (bundle_id, child_product_id),
FOREIGN KEY (bundle_id) REFERENCES Product(id),
FOREIGN KEY (child_product_id) REFERENCES Product(id)
)


Identify Gaps: List questions you'd ask the product team about missing requirements
i. Should inventory updates be real-time or eventual?
ii. Is SKU global or company-specific?
iii. Can SKU be updated after creation?
iv. Can warehouses be shared across companies?
v. Can bundles contain other bundles?
vi. Can a supplier serve multiple companies?
vii. How long should audit history be retained?
Explain Decisions: Justify your design choices (indexes, constraints, etc.)
Indexing Strategy
Improves:
Search
Inventory lookups
Reporting queries
Indexes recommended on:
Product.sku
Inventory.product_id
Inventory.warehouse_id
Inventory_History.changed_at


Self-Referencing Bundle Table
Flexible design
Avoids JSON columns
Allows validation & querying
Use of DECIMAL for Price
Prevents floating-point rounding errors
Industry standard for financial values
Composite Unique Constraints
UNIQUE (product_id, warehouse_id)
Prevents duplicate inventory rows
Enforces business rule at DB level
Inventory History Table
Required for: Audits, Debugging, Compliance
Avoids overloading Inventory table
Separation of Product and Inventory
Product = what
Inventory = where + how many
Enables multi-warehouse support cleanly


Format: Use any notation (SQL DDL, ERD, text description, etc.)
