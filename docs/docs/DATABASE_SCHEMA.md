# NEXORA AI — DATABASE SCHEMA

## Purpose
Define the initial database structure for the NEXORA AI business intelligence platform.

## 1. Businesses
- id: UUID, Primary Key
- name: VARCHAR
- industry: VARCHAR
- created_at: TIMESTAMP

## 2. Products
- id: UUID, Primary Key
- business_id: UUID, Foreign Key
- name: VARCHAR
- category: VARCHAR
- price: DECIMAL
- stock_quantity: INTEGER
- created_at: TIMESTAMP

## 3. Sales
- id: UUID, Primary Key
- business_id: UUID, Foreign Key
- product_id: UUID, Foreign Key
- quantity: INTEGER
- unit_price: DECIMAL
- total_amount: DECIMAL
- sale_date: TIMESTAMP

## 4. Customers
- id: UUID, Primary Key
- business_id: UUID, Foreign Key
- name: VARCHAR
- email: VARCHAR, Nullable
- created_at: TIMESTAMP

## 5. Agent Logs
- id: UUID, Primary Key
- agent_name: VARCHAR
- status: VARCHAR
- input_summary: TEXT
- output_summary: TEXT
- created_at: TIMESTAMP

## 6. Approvals
- id: UUID, Primary Key
- action_type: VARCHAR
- description: TEXT
- status: VARCHAR
- requested_at: TIMESTAMP
- reviewed_at: TIMESTAMP, Nullable

## Database Rules
- Use UUID primary keys.
- Maintain foreign key relationships.
- Validate all incoming data.
- Store timestamps consistently.
- Never store API keys in the database.
- Restrict access to business data.
- Record important agent operations.

## Owner
Abdurehman — Backend and Database.
