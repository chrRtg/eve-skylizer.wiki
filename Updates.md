# Update

## Table of Contents

1. [Update Data](#update-data)

    1. [Update static data from EVE](#Update-static-data-from-EVE)

    2. [Update Prices](#Update-Prices)

    3. [Update Alliance and Corporation data](#Update-Alliance-and-Corporation-data)

    4. [Update Corporation Structures and Citadels](#Update-Corporation-Structures-and-Citadels)

2. [Update the application](#update-the-application)

    1. [MySQL 5.7 or >](#MySQL-5.7-or->)

    2. [MySQL 5.5 or 5.6](#MySQL-5.5-or-5.6)

## Update Data

### Maintenance mode

To enable the maintenance mode, to lock out all users rename `./public/_maintenance.html` to `./public/maintenance.html`. To lift the maintenance mode rename `./public/maintenance.html` back to `./public/_maintenance.html`.

If you would like to have access to your skŸlizer even if maintenance mode is enables edit the `.htaccess` file in server root, enter your IP adress:

~~~apache
RewriteCond %{REMOTE_ADDR} !^101\.202\.111\.222
~~~


### Update static data from EVE

After any major EVE Online the static data used by skŸlizer has to be updated too.

> We use the static data provided by Steve Ronuken ([fuzzwork.co.uk](http://fuzzwork.co.uk/dump/))

Update the static data with a script:

~~~shell
./bin/import-staticdata.sh [--host="<host-name>"] --database="<db-name>" --user="<db-user>" [--pass="<user-password>"]
~~~

For more information or help

~~~shell
./bin/import-staticdata.sh -h
~~~

If the script does not run in your environment you should follow the procedure as described in `./ressource/readme_update.txt`

### Update Prices

To update prices you may use the shell script provided. Two modes are available:

1. update prices of moon ores and raw moon material from Market.fuzzwork API with Jita prices.
2. update all prices fetching them from Eve Database (ESI)

To update prices from your shell or use a cron-tab use the command

~~~shell
/usr/bin/php ./bin/skylizer_console.php update:prices
~~~

To update all prices use the commat `prices-all` in your command

~~~shell
/usr/bin/php ./bin/skylizer_console.php update:prices-all
~~~

### Update Alliance and Corporation data

Updating the alliances and corporations, fetching them from Eve Database (ESI) is only available from the shell. This will take some hours because of the huge ammount of data.

You should run this commands only if required or on a lesser regular shedule like bi-weekly or monthly.

To update alliances from the shell or using a cron-tab use the command

~~~shell
/usr/bin/php ./bin/skylizer_console.php update:allycorp --ally
~~~

If alliances were updated you may update corporations too.

~~~shell
/usr/bin/php ./bin/skylizer_console.php update:allycorp --corp
~~~

### Update Corporation Structures and Citadels

Updating the corporation structures and citadels, fetching them from Eve Database (ESI) is only available from the shell.

You should run this commands each minute. It has a internal sheduler who will load the data from ESI on a convenient interval, in most cases each 5 minutes. If you feel you need less updates run the update each hour or maybe only once a day.

To update corporation structures and citadels from the shell or using a cron-tab use the command

~~~shell
/usr/bin/php ./bin/skylizer_console.php update:structures
~~~

## Update the application

You may update using git or by updating the files manually e.g. by unzipping the distribution.

After updating from GIT please follow these steps:

1. run composer update

    ~~~shell
    composer update
    ~~~

2. clear the caches with

    ~~~shell
    rm -Rf ./data/cache/*
    ~~~

### Database update

Import the SQL files in this order

~~~shell
./ressource/db/skylizer_update_v200.sql.bz2
./ressource/db/skylizer_basedata.sql.bz2
./ressource/db/skylizer_update_v220.sql
~~~

>This files does not overwrite your data like moons, scans, users, roles or permission.

Finally you should update your database to the most current version

- [Update static data from EVE](#Update-static-data-from-EVE) - use FORCE mode
- [Update Prices](#Update-Prices)
