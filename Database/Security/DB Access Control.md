#db #theory #sql

### General concepts

- **Privilege**: permission to do actions on object (Ex: `CONNECT`, `CREATE`, `SELECT`, ...)
  Give: `GRANT privilege ON object TO grantee` (==SQL standard==)
  Take: `REVOKE privilege ON object FROM grantee` (==SQL standard==)
- **Role**: named bundle of privileges, granted to users (or other roles)
- **User**: identity that authenticates (logs in)
- **Group**: informal word = role used as container for many members. 

> Rmk: Syntax and "what object is what" depend on DB

### DBs comparison

| DB         | User                               | Role                                                           | Group                              |
| ---------- | ---------------------------------- | -------------------------------------------------------------- | ---------------------------------- |
| Postgres   | = role w/ `LOGIN`                  | one object type for everything                                 | role w/o `LOGIN` (convention)      |
| MySQL 8+   | `user@host` account                | separate (`CREATE ROLE`), must be activated (`SET ROLE`)       | none                               |
| Oracle     | account, owns schema of same name  | separate (`CREATE ROLE`)                                       | none                               |
| SQL Server | login (server) + user (DB), mapped | separate (server roles, DB roles: `db_owner`, `db_datareader`) | only Windows/AD groups, outside DB |

### NoSQL

$\not\exists$ single standard, concepts (users, roles, privileges) exist in most but "group" rarely a real object.