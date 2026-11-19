#db #sql[[SQL Command Types|DQL Type]]
https://www.youtube.com/watch?v=SSKVgrwhzus&list=PLNcg_FV9n7qZY_2eAtUzEUulNjTJREhQe

Insert in SELECT (alone or query):
```sql
SELECT 123 AS static_number;
SELECT 'hello' AS static_string;
SELECT id, first_name, 'new_customer' AS customer_type FROM customers;
```
- Values taken from query, not from tables
- Useful for testing, adding constants