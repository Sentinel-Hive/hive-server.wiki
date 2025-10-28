# Database

This section describes how the Hive Server manages its database service-- including available endpoints, schema defaults, utilities, and commands for saving, modifying, and managing database content.

## Overview
The database service is one of two main processes launched by the SentinelHive Server (client and db).
It handles persistent storage, querying, and CRUD operations for user data, sessions, and configurations.
The database process starts automatically when you run:
```bash
svh server start -s db
```
or together with the client:
```bash
svh server start
```
Once running, it exposes API endpoints on the port defined in the configuration file (config.yml). If no port is specified, the endpoint will be on the default port.

## Default Schema
The default schema is automatically created when the database service starts for the first time. This includes the following key tables:

| Table | Description |
|---|---|
| users | Stores user credentials and permission levels |
| auth_tokens| Tracks user login sessions and tokens |
| datasets | Holds the file path for .json datasets |

### Defaults
* Admins and non-admin users may be automatically generated if no users exist on first boot.
* Tables are created in a local SQLite file unless overridden in the YAML config.

## Utilities and Commands
All commands are accessed using:
```bash
svh db <COMMAND> [FLAGS]
```
All database commands and options can be viewed at any time with:
```bash
svh db -h #(-h may be replaced with --help, --h, or -help)
```
Database commands may ONLY be run by a logged in admin user. If no database exists, svh db create may be run without admin privileges. Otherwise, every command requires admin status.

### **Create:**

The default template is used to create a new database.

**Flags:**
* --force : May be used to overwrite an existing database file.
* --seed-admins [INTEGER] : Number of admins to create on first initialization
* --seed-users [INTEGER] : Number of users to create on first initialization
* --prompt : Asks for seed counts on first init if not provided (can be disabled using --no-prompt).
```bash
svh db create
```
### **Delete:**

Deleting the current database will not drop databases managed externally (PostgreSQL, MySQL, etc). It will only delete the SQLite database.
```bash
svh db delete
```
### **Reset:**
The database can be reset to factory defaults, useful for restoring schema and seed data.
```bash
svh db reset-template-cmd
```
### **Edit:**
The database template can also be edited in JSON format. The following command will allow for opening and editing the database template.

**Arguments:**
* <json_path> [REQUIRED] - filepath for new database template
```bash
svh db edit-template <json_path>
```

### **Path:**
This command will show the SQLite file path if using sqlite:///; otherwise it will print the URL of the database.
```bash
svh db path
```
### **Tables:**
This command will show the tables and row counts in the database.
```bash
svh db tables
```

### **Schema:**
This command will show the schema for a given table (columns, types, nullable, primary key). The name of the table to view must be given.

```bash
svh db schema <table>
```

### **Show:**
This command will print up to N rows from a table.

**Flag:**
* --limit [INTEGER] : OPTIONAL; number of rows to show (defaults to 10).

```bash
svh db show <table> --limit [INTEGER]
```
### **SQL:**
This command allows for read-only SQL queries (SELECT/CTE). Write commands are allowed with the --write flag.

```bash
svh db sql [OPTIONS] <query>
```

### **Clear Tokens:**
This command revokes all active user authentication tokens (sets revoked_at=now). The --hard flag can be used to DELETE rows.

**Flags:**
* --hard : Hard delete all rows instead of revoking
* --vacuum : Run VACUUM after hard delete (SQLite only)

```bash
svh db clear-tokens [OPTIONS]
```
### **Developer Admin:**
This is a temporary developer command to create or update the developer admin account.
```bash
svh db dev-admin --u [TEXT, default:admin] --p [TEXT, default:admin]
```

***

Other database-related commands can be found in the [server](https://github.com/Sentinel-Hive/hive-server/wiki/Server#authentication-and-database-commands) documentation.
