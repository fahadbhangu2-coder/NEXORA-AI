# NEXORA AI — DATABASE SCHEMA

## Businesses
- id: UUID, Primary Key
- name: VARCHAR
- industry: VARCHAR
- created_at: TIMESTAMP

## Products
- id: UUID, Primary Key
- business_id: UUID, Foreign Key
- name: VARCHAR
- category: VARCHAR
- price: DECIMAL
- stock_quantity: INTEGER

## Sales
- id: UUID, Primary Key
- business_id: UUID, Foreign Key
- product_id: UUID, Foreign Key
- quantity: INTEGER
- unit_price: DECIMAL
- total_amount: DECIMAL
- sale_date: TIMESTAMP

## Customers
- id: UUID, Primary Key
- business_id: UUID, Foreign Key
- name: VARCHAR
- email: VARCHAR, Nullable

## Agent Logs
- id: UUID, Primary Key
- agent_name: VARCHAR
- status: VARCHAR
- input_summary: TEXT
- output_summary: TEXT
- created_at: TIMESTAMP

## Approvals
- id: UUID, Primary Key
- action_type: VARCHAR
- description: TEXT
- status: VARCHAR
- requested_at: TIMESTAMP
- reviewed_at: TIMESTAMP, Nullable

## Security Rules
- Validate incoming data.
- Maintain foreign key relationships.
- Restrict access to business data.
- Never store API keys in the database.
- Log important agent operations.

## Owner
Abdurehman — Backend and Database.