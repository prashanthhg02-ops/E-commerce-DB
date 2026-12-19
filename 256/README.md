# E-commerce database

PostgreSQL schema for a basic e-commerce application. It models customers and saved
addresses, product categories and variants, carts, orders with price snapshots,
payments, and shipments.

## Create the database

From a terminal with PostgreSQL client tools installed:

```text
createdb ecommerce
psql -d ecommerce -f ecommerce_schema.sql
```

Alternatively, create a database named `ecommerce` in your PostgreSQL client and
run `ecommerce_schema.sql` while connected to it.

The schema expects the application to store password hashes (never plaintext
passwords), use ISO 4217 currency codes, and snapshot product names, SKUs, options,
and prices into order items at checkout.
