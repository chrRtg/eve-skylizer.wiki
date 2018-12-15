# Changelog

To update skŸlizer refer to the [update the application](Updates) section of the skŸlizer wiki.

## ToDo

### What's next

- implement users wish list (**feel free to suggest!**)
- darken signatures the older they become
- remove sites after lifetime has been exceeded / cronjob?
- cosmicManager parseScan() - does scan match local system?
- support DSCAN
- scan structures
- scan structure timers (hack them)
- add structure timers

### Maybe to add

- add wormhole metadata (really, we already have enough wormhole mappers who does the job better)

## 2018-12-15 (v2.0.2)

- (D)Scan: Bugfix : comma detection : "2,48 AU" in English client on a German Windows, but "2.48 AU" with English/English

## 2018-11-25 (v2.0.1)

- (D)Scan: added "unscanned" filter and view to (D)Scan
- (D)Scan: on paste autosubmit

## 2018-11-25 (v2.0.0)

- generic fuzzwork data importer (bash script)
- new module "(D)Scan" to analyze and store SCAN results and to enhance the data
- (D)Scan: allow pseudo connetions to High, Low, 0.0 und W-space
- (D)Scan: add wormhole connections
- (D)Scan: make wormhole connections removable
- (D)Scan: link wormhole connections    delete scan button / function
- (D)Scan: jump after scan into current system
- (D)Scan: highlight newly added signatures in table
- (D)Scan: remove signatures because no longer in scan/dscan
- (D)Scan: filter by type
- (D)Scan: filter by type -> set to "show all"
- (D)Scan: system index overlay, click on systemname
- (D)Scan: edit structures of any kind
- Moons / (D)Scan: delete structures
- clean up documentation
- lot of small bug fixes

## 2018-06-22 (V1.1.2)

- hover over struture name or structure owner shows a tooltip with detailed information

## 2018-06-18 (V1.1.1)

- bug fix in user and role management - pages were not accessible if missing database entries

## 2018-06-13 (V1.1.0)

- Structures - which kind structure has been anchored, who is the owner and what is the name of the structure?
- Moons - now skŸlizer show all moons, regardless of some scanned him or not
- Internationalization - regardless if you play Eve with English, Russian, German or French, your moon-scan is understood by skŸlizer
- Stability & Security - core parts of the code has been improved for stability and safety
- improved command line updater (see [Updates](Updates)) (you may have to change your cron-job!)
- updated database dump with full alliance and corporation database and fresh EVE Online static data from 30.05.2018.
- PHP 7.1 is now minimum requirement, PHP 7.2 is preferred.

## 2018-05-16 (V1.0.3)

- big code update to allow smooth database structure update to prepare future improvements
- small bug fixes to improve the user manangement
- from root directory start the db-migration with `./vendor/doctrine/doctrine-module/bin/doctrine-module migrations:migrate`. You may add `--dry-run` to read first about the changes to your database.

## 2018-05-10 (V1.0.2)

- solved issue #5: update all "[http://imageserver.eveonline.com/*](http://imageserver.eveonline.com/*)" links to use "https" instead of "http".

## 2018-04-10 (V1.0.1)

- fixed problem with login, thanks to Elexia Beacon for the bug report
- small changes and updates on the layout