Go to [https://github.com/anahitasocial/anahita](https://github.com/anahitasocial/anahita) and fork Anahita

Now you need to clone your fork to your local (i.e your computer) and create an Anahita installation. First make sure you you have Git and Composer installed on your machine. You can install Composer using the following command:

`curl -s http://getcomposer.org/installer | php`

In OSX the root of web directory is usually _~/Sites_ so after opening your shell command:

Go to the sites directory

`cd Sites`

Clone your anahita fork from your github account

`git clone git@github.com:YorRepository/anahita.git anahita`

Go to the anahita directory

`cd anahita`

Run the composer update command to get all the required dependancies

`composer update`

Create a symlink to the anahita command line reader

`ln -s bin/anahita anahita`

The following command should give you the list of available commands

`php anahita list`

Initiate your anahita installation. Follow the instructions so anahita gets installed.

`php anahita site:init`

Point your browser to _~/Sites/anahita/www/people/session_ and create a new account. The first account is the super admin.

Get the list of available apps to install

`php anahita package:list`

Install some apps

`php anahita package:install groups topics photos pages todos`

You can even feed data from an existing anahita installation that you have

`php anahita db:load path/to/your/dump/file/data.sql`

