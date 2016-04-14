**Mail Job**
````
php public/index.php queue doctrine default --start --timeout=60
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



* Update TVTC Status each day 

   * php public/index.php updateTvtcStatus

* update the expiration flag of organization meta

   * php public/index.php updateExpirationFlag