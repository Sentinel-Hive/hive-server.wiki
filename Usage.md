# Using SentinelHive CLI

## Syntax
The CLI is made to be as simple as possible. Most commands follow the structure as seen in the code block below, where you start the command with `svh` and follow with the specific command you would like to run and then predefined arguments for that command.
```bash
svh <COMMAND> {ARGUMENTS} [FLAGS]
```
You can also specify some flags and if at any point, you are confused, the `--help` flag is very useful!


As of the writing of this documentation, the CLI is capable of performing CRUD operations on a custom server and database.

## The Server
The SentinelHive Server uses FastAPI and Uvicorn to create and serve data. In addition to this, a YAML file is used to define the port, host, and database URL, which is used by the server. For more information about defining your own configuration, [Configurations/Server](Click Here)

Currently, you can start, stop, and change the configuration file for your server.


## Database
