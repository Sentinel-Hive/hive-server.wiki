# Hive Server
Welcome to the SentinelHive Server page! Here, we will talk about the `server` component of the CLI.

This component is used to manage API services/servers on a system given a (`.yml`) configuration file. Here, we perform CRUD operations on the system which lead to the creation of two separate processes, "client" and "db". After these processes are created, their corresponding endpoints are created and accessible from the server and a specific port.

## src/svh/server/*
This directory is what contains the specific CRUD functionality for the server. Here we have:
    - `main.py`: Specifies the commands to run, defines the message in *--help*, and calls the CRUD logic for the server.
    - `crud.py`: Specifies the logic for the server services, including the creation, reading, updating, and deleteing.
    - `helper.py`: Specified helper functions for the other files. These are primarily used in the *crud.py* file.
    - `config.yml`: Default configuration file, which is used to define server and service configuration.

Outside of actual files, this directory also contains two folders: `client_api` and `db_api`. These directories each contain a `main.py` file which defines the endpoints which are accessible to each service.
