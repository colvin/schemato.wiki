# schemato

A database migration management tool.

***

`schemato` was designed for use in application containers that depend on an external PostgreSQL database. There are a number of considerations for such an application:

- The application and the PostgreSQL server may be initializing at the same time.
- The database used by the application may or may not have been created.
- The schemata upon which the application depends may or may not exist.
- The schemata upon which the application depends may or may not be at its latest version.
- The application, not the database server, cares about the schemata.

While some of these considerations are solved by ORM frameworks, some applications may not be a good fit for an ORM and some developers prefer to hand-craft their schema definitions. `schemato` attempts to put the management of the schemata in control of the application that is using them without requiring support for that activity directly in the application itself.

`schemato` uses a sequential schema versioning model based on SQL files. Each SQL file encodes its version number in the file name, and each file is applied to the database in order. The versions that have been applied are recorded in a table within a schema named `schemato`, along with a timestamp, and when invoked `schemato` will apply all SQL files, in order, whose version has not been previously applied.

The behavior of `schemato` is as follows:

1. The directory provided by the `-s` option is searched for files whose name consists of four digits and the suffix `.sql` (for example, `0001.sql`). Each file's name is converted to a version number.
1. A connection to the PostgreSQL server is initiated within a retry loop, without an explicit database name. A finite number of attempts is made before giving up. This allows the database server time to initialize and become ready to accept connections if it has been started at the same time as the application.
1. Once connected, an advisory lock is obtained and a check for the database is made. If the database does not exist, it is created.
1. The anonymous connection is dropped and a new connection is made, this time to the target database.
1. The advisory lock is obtained.
1. The `schemato` schema is created if it does not exist. When created, the schema version `0` is recorded to indicate when the database was provisioned.
1. The installed versions of the schemata are loaded from the log.
1. Each available schema version is considered in order. If the version has already been applied, no action is taken and processing continues to consider the next version.
1. If a version has not been applied, the SQL file's contents are loaded, a transaction is started, and the SQL file's contents are executed. If execution is successful, the version is logged as applied and the transaction is committed. If execution fails, the transaction is rolled back and `schemato` terminates with an error. The `--force` option can be used to continue to the next version regardless of any errors applying the version.
1. Once all available versions have been applied or determined to have already been applied, processing is complete. The connection is closed and `schemato` exits.

See the [testapp](https://github.com/colvin/schemato/tree/master/testapp) for an example of how to use `schemato` in conjunction with a PostgreSQL-backed CRUD API.

`schemato` can be used from the command-line as an operational tool for managing a PostgreSQL database, but it was designed to be used in application containers. The typical pattern is to have a container's entrypoint script invoke `schemato` prior to invoking the application itself, ensuring that the database is completely configured before the application is started or that the application is not started when the database has not been completely provisioned.