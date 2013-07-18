When in an anahita directory, you can type `php anahita` to see a list of available commands. To see a help for each command try typing `php anahita help command_name`.

## Usage:
[options] command [arguments]

## Options:
**--help** or **-h** 

Display this help message.

**--quiet** or **-q** 

Do not output any message.

**--verbose** or **-v** 

Increase verbosity of messages.

--version** or **-V 

Display this application version.

**--ansi**              

Force ANSI output.

**--no-ansi**

Disable ANSI output.

**--no-interaction** or **-n** 

Do not ask any interactive question.

## Available commands:

**compressjs**     

Compresses the javascript files
       
**help**

Displays help for a command

**list**

Lists commands

### db

**db:dump**

Dump data to a sql file

**db:load**

Load data from a sql file into the database

**db:load:live**

Load live data

**db:migrate:list**

list available migrations

**db:migrate:new**

Generate a migration for a component

**db:migrate:rollback**

Rollback the database migration for a component

**db:migrate:up**

Run the database migration for a component

**db:schema:dump**

Dumps the schema for a component into its schema.sql file

### git

**git:checkout**

Creates a new branch for git

**git:delete**

Pushes a branch to remote

**git:pull**

Pull a branch to remote

**git:push**

Pushes a branch to remote

### package

**package:install**

Install a package into the site

**package:list**

List of packages

**package:uninstall**     

Uninstalls a package

Here are some important commands :

### site:init
Initializes a site.
Usage : `php anahita site:init`
Options :
--database-dump : Use an existing database dump instead of default installation sql files
--database-name : The database name for the site
--database-user : The database user. For example root
--database-password : The database password
--database-host: The host address to where the database server is. Defaults to localhost or 127.0.0.1
--database-port: The port for the database server. Defaults to 3306
--drop-database: If this flag is set, then if there is any existing database, it will be dropped. **Be extra careful with this option as it may cause losing data**

**note**
If the database information above is not provided, anahita will prompt you to enter those during the initialization.

### package:install
Installs a package. A package can contain one or many components
Usage : `php anahita package:install {package_name1} {package_name2} etc.`
Example : `php anahita package:install photos todos connect`

### db:migrate:up
Run the database migration for all the components
Usage : `php anahita db:migrate:up`