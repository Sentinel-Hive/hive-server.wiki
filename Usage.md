# Using SentinelHive CLI

## Syntax
The CLI is made to be as simple as possible. Most commands follow the structure as seen in the code block below, where you start the command with `svh` and follow with the specific command you would like to run and then predefined arguments for that command.
```bash
svh <COMMAND> {ARGUMENTS} [FLAGS]
```
You can also specify some flags and if at any point, you are confused, the `--help` flag is very useful!


As of the writing of this documentation, the CLI is capable of performing CRUD operations on a custom server and database.

## The Server
The SentinelHive Server uses FastAPI and Uvicorn to create and serve data. In addition to this, a YAML file is used to define the API port(s), host, and database URL, which is used by the server. For more information about defining your own configuration, checkout the `Server` section!

Currently, you can either use the default configuration, or pass in your own! If the configuration file is impropperly created, default values are built in.

**Visit `Server` for more technical documentation!**

## Database
The SentinelHive Database manages all persistent data for the Hive Server, including users, sessions, and event logs. It is powered by SQLAlchemy and supports both local SQLite files and external database engines defined in the configuration file. Similar to the server, you can use the built-in defaults or specify a custom database path or URL in your YAML configuration. If the configuration is missing or invalid, the database will automatically fall back to safe default settings.

The current dataset being used is the CIC-IDS2017 dataset. This dataset was retrieved from the following source:

Iman Sharafaldin, Arash Habibi Lashkari, and Ali A. Ghorbani, “Toward Generating a New Intrusion Detection Dataset and Intrusion Traffic Characterization”, 4th International Conference on Information Systems Security and Privacy (ICISSP), Portugal, January 2018.

**Visit `Database` for more technical documentation.**