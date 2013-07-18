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

### server

**server:delete**

Deletes a server

**server:init**

Initializes a server

**server:update**

Updates a server

### site

**site:configuration**

Provides the ability to set some of the site configuration through command line

**site:init**

Initializes the site by linking necessary files, setting up the database and creating an admin user

**site:symlink**

Symlinks the site