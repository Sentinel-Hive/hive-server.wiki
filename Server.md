# Hive Server
Welcome to the SentinelHive Server page! Here, we will talk about the `server` component of the CLI.

This component is used to manage API services/servers on a system given a (`.yml`) configuration file. Here, we perform CRUD operations on the system which lead to the creation of two separate processes, "client" and "db". After these processes are created, their corresponding endpoints are created and accessible from the server and a specific port.

**Available Services:**
- client
- db

---

## Start, Stop, and List
The functionality currently implemented supports the following commands:

### Server Start
Starting the server and its services is simple! To start both *db* and *client* services, run:
```bash
svh server start
```
However, if you want to run only one of the two services, use:
```bash
# svh server start -s <service name>
svh server start -s client
```

### Server Stop
Stopping the server and its services is also extremely simple! To stop both servcies, run:
```bash
svh server stop
```
But, if you would like to stop a specific service, use:
```bash
# svh server stop -s <service name>
svh server stop -s client
```

### Server List
Finally, you can list all running services using the command:
```bash
svh server list
```
This command should print the service name and its PID number, if running.

---

## Defining Server Configuration
The startup configuration file can be located in the directory: `~/hive-server/src/svh/commands/server`. At the moment, you can define the following from *config.yml*:

    - **host**: Which can either be an IP address or a domain.
    - **client_port**: Which defines what port the client service will listen on.
    - **db_port**: Which defines what port the db service will listen on.

### Configuration Syntax
Below is an example of how you can currently define your configuration file so that any device on the same network can connect and access the API endpoints.
```yml
server:
  host: "0.0.0.0"
  client_port: 8000
  db_port: 8001
```

### Configuration Commands
You can currently either *show* or *edit* your `config.yml` using:
```bash
svh server config edit # to edit

# or

svh server config show # to display it
```
This action edits the built in default configuration file, WITH NO BACKUPS. So it is recommended to either pass in your own config with the `-c` flag in the startup command, OR, make a note of your previous configuration file before making any changes.

### Custom Configurations
After you have made your own configuration file, you can pass it into the server with:
```bash
svh server start -c ~/<PATH_TO_CONFIG>
```

This does NOT override the default, so make sure that you pass this in at each start of the server. If any part of your configuration is not correctly defined, don't stress, it will fall back to the default(s):

- host: `0.0.0.0`
- client_port: `5167`
- db_port: `5169`

---

## Directories and Contents
Here, the directory specifically referenced is the `~/src/commands/server` directory and all of its contents. Below is a bulletted list of all the files within this directory and a brief overview of their contents.

- **main.py**: This file is where we define all the subcommands for the API Server CRUD operations!

---

## Authentication and Database Commands

### Login:
**Flags:**
* --u [TEXT] : REQUIRED, username
* --p [TEXT] : REQUIRED, password
* --ttl [INTEGER] : Optional, session ttl in seconds (default: 3600)
* --base-url [TEXT] : Optional, Base URL of the Client API [env var: SVH_API_BASE] (default: http://127.0.0.1:5169)
* --replace : Optional, Auto-logout the existing session if present and login with new credentials.
```bash
svh db login --u <username> --p <password>
```
### Logout:

**Flag:**
* --base-url [TEXT] : Optional, Base URL of the Client API [env var: SVH_API_BASE] (default: http://127.0.0.1:5169)

```bash
svh db logout
```

### Users:
The users commands are admin-only utilities. These include creating a new user, seeding several new users, and inserting given values into a specific table.

#### Create:
This command creates ONE user.

**Flags:**
* --admin : If used, indicates that the new user should be an admin.
* --base-url [TEXT] : URL of the Client API

```bash
svh server users create [--admin]
```

#### Seed:
This command creates several admins or users.

**Flags:**
* --admins [INTEGER] : number of admins (default : 1)
* --users [INTEGER] : number of users (default : 5)
* --base-url [TEXT] : URL of Client API
```bash
svh server users seed --admins 4 --users 10   # would create 4 admin users and 10 non-admin users
svh server users seed                         # would create one admin user and 5 non-admin users
```

#### Insert:
This command allows for inserting custom data, or allowing for migration of existing data to a new database.

**Flags:**
* --values [TEXT] : REQUIRED; JSON object of column values
* --base-url [TEXT] : URL of the Client API
```bash
svh server users insert <table_name> --values <JSON_object_text>
```
#### Inspect:
This command provides local database inspections. The commands include tables, schema, show, and sql. These commands are formatted exactly as shown in the [Database](https://github.com/Sentinel-Hive/hive-server/wiki/Database#tables) documentation. Usage of these commands requires a logged-in admin user.
```bash
svh server inspect [tables, schema, show, sql]
```