# Logistics & Supply Chain Analytics

End-to-end data engineering project using the Medallion architecture on **Databricks Free Edition** (PySpark, Spark SQL, Delta tables, Jobs, Dashboards).

## Business questions
- How are orders, revenue and cancellations trending?
- How often are deliveries late, and for which carriers?
- Which items are low on stock, and how full is each warehouse?

## Architecture
`CSV files (volume) -> Bronze -> Silver -> Gold -> Dashboard`

| Layer | What happens |
|---|---|
| Bronze | 11 source files loaded as they are, with `added_by` and `added_on` audit columns |
| Silver | Column mapping, null handling, type casting, de-duplication on key |
| Gold | Star schema with surrogate keys |

The pipeline reads two metadata tables, `source_config` (which objects to load) and `column_mapping` (columns, types, default values).

## Data
- 5 CSV sources: customers, products, orders, shipments, deliveries
- 6 operational tables exported to CSV from the project's SQL script: suppliers, warehouses, carriers, purchase_orders, purchase_order_items, inventory

## Gold model
- Dimensions: date, customer, product, supplier, warehouse, carrier
- Facts: orders, shipment, delivery, inventory, purchase

## Orchestration
Job `Master_Data_Process`: `bronze -> silver -> gold`, with email notifications.

## Dashboard results
| Report | KPI | Value |
|---|---|---|
| Order & Sales | Total orders | 1,000 |
| | Revenue (excluding cancelled) | 26.14M |
| | Cancellation rate | 4.5% |
| Shipment & Delivery | Shipments | 900 |
| | Late deliveries | 492 (54.7%) |
| | Shipping cost | 418.1K |
| Inventory & Warehouse | Available stock | 29,800 |
| | Inventory value | 121.34M |
| | Low stock items | 77 |

## Limitations and next steps
- Full load only. Next: incremental load with watermark and MERGE.
- Surrogate keys are regenerated on each run. Next: stable keys and SCD Type 2.
- No automated data quality checks or custom audit table yet.
- Source database is simulated with CSV exports.

## Screenshots

### Pipeline run
![Job run](Successfully%20Run.jpg)

### Order & Sales
![Sales dashboard](Dashboard%201.jpg)

### Shipment & Delivery
![Delivery dashboard](Dashboard%202.jpg)

### Inventory & Warehouse
![Inventory dashboard](Dashboard%203.jpg)
