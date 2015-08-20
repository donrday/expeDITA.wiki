
Final touch:
In expedita/runtime.php, adjust these settings as needed. They are "deep" in the sense that they apply to any application you might run in your production environment.

    // DEEP CONFIG #TIME ZONE: Set per the zone for keying time-based services (cache age, cron jobs, comment timestamps etc.)
    date_default_timezone_set('UTC'); 

    // DEEP CONFIG #ERRORS: Use TRUE when deploying for production use; use FALSE to allow dev messages to show.
    define('IN_PRODUCTION', FALSE); 

For developer consideration: should these values be moved out to the serverconfig.php file for ease of setting, and to obviate need to edit the core package at all?
