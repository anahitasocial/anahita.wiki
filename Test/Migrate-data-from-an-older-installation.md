With the introduction of composer and command line site configuration, the older version of Anahita requires to move to the new version. Here's an instruction on how to do that.

First you need to export a database dump from your existing installation. Then copy the database dump somewhere in your server. Make sure the database dump is not an archive file (zip, gz). 

Then you need to setup a fresh Anahita installation on your server. Visit [Getting Started](Getting-Started) and follow **Setting up a project**.

Once you have a fresh installation, you need to initialize your site described the same way as in [Getting Started](Getting-Started), but instead of using the default database file you need to use your exported database dump. This is how you do it:

`php anahita site:init --database-dump=/path/to/your/database/dump`

This should prompt you to enter your database information. 

After the installation, you need to install all the apps that you already had on your existing installation. Here is the command format:

`php anahita package:install {app1} {app2} ... {appn}`

and here is an example:

`php anahita package:install photos`

Then you need to run the migration on your existing data using this command:

`php anahita db:migrate:up`

Your site should be ready now. Just point your webserver to 'www' folder of your new Anahita installation. This is a public folder. (example: http://yourdomain/myproject/www)