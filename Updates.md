# Update the application

You may update using git or by updating the files manually e.g. by unzipping the distribution. 

After updating from GIT please follow these steps:

1. run composer update 
   `composer update`
2. clear the caches with 
   `rm ./data/cache/*.php`

###  MySQL 5.7 or better

1. check if a migration update is available
   `./vendor/doctrine/doctrine-module/bin/doctrine-module migrations:status`
2. migrate (update) database with 
   `./vendor/doctrine/doctrine-module/bin/doctrine-module migrations:migrate`
3. repeat step 3. - if "New Migrations" indicate furter migrations repeat steps 4. and then 3. again.

###  MySQL 5.5 or 5.6

1. please import the SQL file in `./ressource/db_update/skylizer_180613-upd_nodata.sql.bz2`
   This file does not overwrite your scanned moons, users, roles or permission. 

# Update Data

To update data a command line tool offer you some opportunities.  To learn about the available options use the command  ``` /usr/bin/php -f ./bin/skylizer_console.php --help```.


## Update Prices

Updating the prices, fetching them from Eve Database (ESI) is only available from the shell.

To update prices from the shell or using a cron-tab use the command
 ``` /usr/bin/php -f ./bin/skylizer_console.php update:prices```.

## Update Alliance and Corporation data

Updating the alliances and corporations, fetching them from Eve Database (ESI) is only available from the shell. This will take some hours because of the huge ammount of data. 

You should run this commands only if required or on a lesser regular shedule like bi-weekly or monthly.

To update alliances from the shell or using a cron-tab use the command
` /usr/bin/php -f ./bin/skylizer_console.php update:allycorp --ally` 

If alliances were updated you may update corporations too.
` /usr/bin/php -f ./bin/skylizer_console.php update:allycorp --corp`

## Update static data from EVE

After any major EVE Online the static data used by skŸlizer has to be updated too.

This is quite simple if you follow these steps:

### 1. fetch fresh static data

> download them from Steve Ronuken ([fuzzwork.co.uk](http://fuzzwork.co.uk/dump/))

~~~shell
wget https://www.fuzzwork.co.uk/dump/latest/invCategories.sql.bz2

wget https://www.fuzzwork.co.uk/dump/latest/invGroups.sql.bz2

wget https://www.fuzzwork.co.uk/dump/latest/invMarketGroups.sql.bz2

wget https://www.fuzzwork.co.uk/dump/latest/invTypes.sql.bz2

wget https://www.fuzzwork.co.uk/dump/latest/invTypeMaterials.sql.bz2

wget https://www.fuzzwork.co.uk/dump/latest/mapDenormalize.sql.bz2

wget https://www.fuzzwork.co.uk/dump/latest/mapLocationWormholeClasses.sql.bz2

wget https://www.fuzzwork.co.uk/dump/latest/mapSolarSystemJumps.sql.bz2

wget https://www.fuzzwork.co.uk/dump/latest/trnTranslations.sql.bz2

~~~

### 2. import to your database

Execute this command in the same directory the files from above are located.

`bzcat *.bz2 | mysql <your database> -u root -p `

if this import was successful you may remove the import files.

### 3. update database indices

Gain access to your database and execute the following SQL code:

~~~mysql
ALTER TABLE `invCategories` 
ADD INDEX `idx_cat_name` (`categoryName` ASC);

ALTER TABLE `invGroups` 
ADD INDEX `idx_ig_cid` (`categoryID` ASC),
ADD INDEX `idx_ig_gname` (`groupName` ASC);

ALTER TABLE `invMarketGroups` 
ADD INDEX `idx_mg_parent` (`parentGroupID` ASC),
ADD INDEX `idx_mg_name` (`marketGroupName` ASC);

ALTER TABLE `invTypes` 
ADD INDEX `idx_it_group` (`groupID` ASC),
ADD INDEX `idx_it_name` (`typeName` ASC),
ADD INDEX `idx_it_mgroup` (`marketGroupID` ASC);

ALTER TABLE `invTypeMaterials` 
ADD INDEX `k_typeid` (`typeID` ASC)  COMMENT '',
ADD INDEX `k_mtypeid` (`materialTypeID` ASC)  COMMENT '';

ALTER TABLE `trnTranslations` 
ADD INDEX `idx_tt_tcid` (`tcID` ASC),
ADD INDEX `idx_tt_kid` (`keyID` ASC),
ADD INDEX `idx_tt_text` (`text`(20) ASC),
ADD INDEX `idx_tt_lang` (`languageID` ASC);

ALTER TABLE `mapDenormalize` 
ADD INDEX `md_IX_name` (`itemName`(15) ASC),
ADD INDEX `md_IX_groupid` (`groupID` ASC),
ADD INDEX `md_IX_typeid` (`typeID` ASC);

ALTER TABLE `mapSolarSystemJumps` 
ADD INDEX `IDX_fromSolar` (`fromSolarSystemID` ASC),
ADD INDEX `IDX_toSolar` (`toSolarSystemID` ASC);
~~~

