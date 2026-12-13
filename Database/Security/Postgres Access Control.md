#db #postgres #sql

In [[PostgreSQL]] everything is a **role** => users and groups not separate objs, they're just names for how a role is used.

Postgres specifications:
- **Privilege**: Owner of obj has all privileges on it
- **Role**: Named identity that can own obj and hold privileges. Roles have attributes = properties not tied to obj defining what can do at sys lvl (Ex: `LOGIN`,`SUPERUSER`,`CREATEDB`,`CREATEROLE`,`PASSWORD`)
- **User**: = role w/ `LOGIN` (`CREATE USER x` = `CREATE ROLE x LOGIN`)
- **Group**: role w/o `LOGIN` (can't connect) usually used to hold privileges (privileges container, can still own objs), other roles are members (which inherits group privileges). 

### Create a user

```sql
CREATE USER user_name WITH PASSWORD 'pwd';
CREATE ROLE user_name WITH LOGIN PASSWORD 'pwd'; -- equivalent
```

- Defaults: not superuser, no `CREATEDB`, no `CREATEROLE`
- ==No separate role needed== (user already is a role)
- ==Default Postgres lets any role `CONNECT` to any DB== (privilege granted to `PUBLIC`) => to truly isolate `REVOKE CONNECT ON DATABASE db FROM PUBLIC;`

### Isolated DB creation

```sql
CREATE USER user WITH PASSWORD 'pwd';
CREATE DATABASE db OWNER user;
REVOKE CONNECT ON DATABASE db FROM PUBLIC;
```