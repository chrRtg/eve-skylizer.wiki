# Install skŸlizer

To install  you may click in github the Download button to get skŸlizer as a ZIP archive. Or you may either clone it using the git command.

### :warning: consider before you install

This guide is written with a Unix server in mind. However, commands and syntax differ on various environments.

**Example**

```sh
# works on Linux
mysql -u root -p skylizer <./skylizer_install.sql

# works on Windows
mysql --user=root --password=skylizer --database=dbname
```

##  Install

If the download or pull is complete, unpack the archive to some directory.
It can be your web server home directory (e.g. `/var/www/html`).

Then run [composer](https://getcomposer.org) as follows:

```sh
composer install
```

or (dependant on your configuration)

```bash
php composer install
```

The composer command will install the dependencies, in particular Zend Framework 3 and Doctrine 2 and some more.

Add some directories manually:

```sh
mkdir ./data/cache
mkdir ./data/log
mkdir ./data/storage
```

If required adjust permissions for all files and directories:

```sh
sudo chown -R www-data:www-data data
sudo find ./ -type f -exec chmod 664 {} \;
sudo find ./ -type d -exec chmod 775 {} \;
```

## Database setup

Login to MySQL client:

```sh
mysql -u root -p
```

Create database:

```sql
CREATE DATABASE skylizer;
GRANT ALL PRIVILEGES ON skylizer.* TO skylizer@localhost identified by '<your_password>';
FLUSH PRIVILEGES;
quit
```

Import database from your skŸlizer respository:

```sh
cd ./ressource/db/
bunzip2 *.bz2
mysql -u root -p skylizer <./skylizer_install.sql
mysql -u root -p skylizer <./skylizer_basedata.sql
mysql -u root -p skylizer <./skylizer_update_v220.sql
```

## Apache virtual host

Then create an Apache virtual host.

>Please mind: you direct your web server to the ./public subfolder of skŸlizer.

```apache
<VirtualHost *:80>
    ServerName <your web server name, e.g. skylizer.your.domain.com>
    DocumentRoot /path/to/skylizer/public

    <Directory /path/to/skylizer/public/>
        DirectoryIndex index.php
        AllowOverride All
        Require all granted
    </Directory>
</VirtualHost>
```

## skŸlizer application Configuration

Create `config/autoload/local.php` config file by copying its distrib version:

```sh
cp config/autoload/local.php.dist config/autoload/local.php
```

Edit **`config/autoload/local.php`** and set various parameters. Hint: you may look out for '// @' inside the file in order to identify where settings have to made.

> **Please mind:** below you'll find some configuration examples. Text in **arrow brackets** ('<' and '>') has to be replaced by your input. The arrow brackets have to be **removed** too.

### local.php : add Database connection

Please enter your database connection details and credentials.

```php
'doctrine' => [
    'connection' => [
        'orm_default' => [
            'driverClass' => PDOMySqlDriver::class,
            'params' => [
            // @ Change database connection to your needs
                'host'     => '<127.0.0.1>',
                'user'     => '<skylizer>',
                'password' => '<db-password>',
                'dbname'   => '<skylizer>',
            ]
        ],
    ],
],
```

### local.php : EVE Online SSO access

First go to [EVE Online developers portal](https://developers.eveonline.com/applications) to obtain some credentials.
What you need to have available is:

> your webserver URL. Please add `/auth/index` to your URl in order to generate the *redirect URL*
> as scope please add `publicData`, `esi-location.read_location.v1`, `esi-universe.read_structures.v1`, `esi-corporations.read_structures.v1` and `esi-industry.read_corporation_mining.v1`

```php
'eve_sso' => array (
    // @ generate a new EVE application at https://developers.eveonline.com/applications
    'clientId'          => '<generate it at https://developers.eveonline.com/applications>',
    'clientSecret'      => '<generate it at https://developers.eveonline.com/applications>',
    'redirectUri'       => '<your application base URL>**/auth/index',
    'scope' => [
        // @ while generating your EVE application take care to add these scopes
        'publicData',
        'esi-location.read_location.v1'
],
```

### local.php : User & Corporation access

Please add at least your EVE Online player name right to ´admin´ to enable access to yourself.
Then you may add some friends into ´user_allow´ or add your corporation (full name, not ticker!) into ´corp_allow´. You also may grant one or more alliances access using ´ally_allow´. 
If you would like to allow anybody to access your application and to override any setting made in ´user_allow´ and ´corp_allow´ you may set ´allow_all´ to ´YeS´. Then please mind the upper and lower case!

```php
'auth' => [
    // @ Change to reflect your needs
    'allow_all' => 'no', // set to 'YeS' (mind the upper and lower case!) **to allow to any Eve-User to get access as a regular user**
    'admin' => ["<your player name>"],
    'corp_allow' => ["<your corporation>", "<another corporation>"],
    'user_allow' => ["<some player not in the corportions above", "<another player name>"],
    'user_deny' => ["<some spy in your corporation", "<another spy in your corporation>", "<your CEO's name (joke...)>"],
],
```

### local.php : Logging

You may change the logging level. By default only errors or critical errors are logged.
In case you wan to get more or less information the supported logging levels are: EMERG, ALERT, CRIT, ERR, WARN, NOTICE, INFO and DEBUG.
To change the log level set ´priority´ from ´Logger::ERR´ e.g. to ´Logger::DEBUG´ to switch to a log level of DEBUG - which is very noisy.
Logfiles are beeing stored in ´./data/log/´, one file each day. Please log-rotate them to avoid exceeding your hard drive capacity.

```php
    'log' => [
        'MyLogger' => [
            'writers' => [
                [
                    'name' => 'stream',
                    // @ Change loglevel to your needs, recommended Logger::ERR
                    // supported levels: EMERG, ALERT, CRIT, ERR, WARN, NOTICE, INFO, DEBUG
                    'priority' => Logger::ERR,
                    'options' => [
                        'stream' => './data/log/atlog_'.date('ymd').'.log',
                    ],
                ],
            ],
        ],
    ],
```

### Update  database

Now it's time to load the database with fresh data from EVE.

1. Update the static data

~~~sh
./bin/import-staticdata.sh [--host="<host-name>"] --database="<db-name>" --user="<db-user>" [--pass="<user-password>"] -f
~~~

2. Update the prices

~~~sh
/usr/bin/php ./bin/skylizer_console.php update:prices
~~~

### GO-GO

> As a final step clear the caches with

~~~sh
rm -Rf ./data/cache/*
~~~

Now you should be able to see the skylizer website by visiting the link "[http://skylizer.your.domain/](http://skylizer.your.domain/)".

If he run well please have look at the [Update the application](Updates) page in this wiki to learn how to update prices, corporation and alliances as well the Eve static data.

## BANG!- big problem?
Does your Skylizer look like this, with a fat huge error message?

```php
Fatal error: Uncaught Laminas\ServiceManager\Exception\ServiceNotFoundException: Unable to resolve service "MyLogger" to a factory;
```

In this case please clear the application caches with **`rm -Rf ./data/cache/*`** and reload your browser.

## Development

You're invited to add modules or enhance functionality to skŸlizer or even build your own application on it.
I'm happy to support you or to speed up end enhance the development as part of a team.
We also may discuss via EVE ingame mail, TS or even better discord.

To enable development mode:

```sh
composer development-enable
```
