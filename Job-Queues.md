**Mail Job**
````
php public/index.php queue doctrine mail --start --timeout=60
````
* timeout is in minutes, after which script is expected to terminate, here it will terminate after 1 hour (60 min.)

````
php public/index.php quoteCleanup
````
* Clean up cancelled quotes

````
php public/index.php courseEventsNotify
````
* Send periodic notifications to course events' subscribers

````
    php public/index.php updateTvtcStatus
````
* Update TVTC Status each day 

````
    php public/index.php updateExpirationFlag
````
* update the expiration flag of organization meta
