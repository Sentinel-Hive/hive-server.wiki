# Hive Server
Welcome to the SentinelHive Server page! Here, we will talk about the `server` component of the CLI.

This component is used to manage API services/servers on a system given a (`.yml`) configuration file. Here, we perform CRUD operations on the system which lead to the creation of two separate processes, "client" and "db". After these processes are created, their corresponding endpoints are created and accessible from the server and a specific port.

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
# svh server start-<service name>
svh server start-client
```

### Server Stop
Stopping the server and its services is also extremely simple! To stop both servcies, run:
```bash
svh server stop
```
But, if you would like to stop a specific service, use:
```bash
# svh server stop-<service name>
svh server stop-client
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

---

## src/svh/commands/server/*
This directory is what contains the specific CRUD functionality for the server. Here we have:

- `main.py`: Specifies the commands to run, defines the message in *--help*, and calls the CRUD logic for the server.

- `crud.py`: Specifies the logic for the server services, including the creation, reading, updating, and deleteing.

- `helper.py`: Specified helper functions for the other files. These are primarily used in the *crud.py* file.

- `config.yml`: Default configuration file, which is used to define server and service configuration.

Outside of actual files, this directory also contains two folders: `client_api` and `db_api`. These directories each contain a *main.py* file which defines the endpoints which are accessible to each service.
