## Prerequisites

To mimic use of SQL foreign keys in cross-table unions, file-based operations require PHP's array_column feature, which pre-reqs a dependency on PHP 5.5 as the base level. Simple file browser applications may fall back to PHP 4, but the CMS-like options linking users to files will require PHP 5.

Test environments known to work:
- Wampserver 2.5: Apache 2.4.9, PHP 5.5.12

Production environments known to work:
- x10Hosting: Apache 2.4.10, PHP 5.5

Turn on features required by the expeDITA core framework:

- PHP: Enable extensions: php_xsl, php_pdo_sqlite, and php_sqlite3 (deprecated).
- Apache: Enable module: mod_rewrite in file bin/apache/apache2.4.x/conf/http.conf

Notes: 

1. Some XML features in PHP are known to change between releases (XSLT write permission defaults to off since PHP 5.4.3 for example). When moving to any PHP levels above those tested above, full testing of XML/XSL features is always recommended.

2. In Windows, Skype normally has port 80 reserved for alternate use. In this case, Wampserver will typically hang in the red or orange phase of its startup due to conflicts on port 80. The workaround in Skype is to open to Tools > Options > Advanced > Connections and uncheck "Use port 80 and 443 for additional incoming connections".

3. Always restart the Wampserver services after any PHP or Apache configuration change. That is all.

### Install and configure the DTDs (must do!)

Upload the ditadtd.zip file to the hosting server and unzip/uncompress it in a staging folder. Move the inner folder 'DITADTD' to its intended location, and (normally) place the catalog file at "../../etc/xml/catalog" (relative to the server root). Adjust the server config file as needed to make the paths equivalent.

### Define the server (must do!)

[This is an awful procedure, but it can be automated. Documenting the ugly bits for now to make that process easier when someone gets time to work on it.]

Edit autoconfig to enable the two initial echo lines, save, and run it (hostname/autoconfig.php). This will report the name to give your config file. Restore the removed comments, then copy a config file, using your config information to rename it.

These constants represent settings whose values or paths are peculiar to the operating systems or host code under which they are run (the hostname needed for URL construction, or Linux vs Windows paths for example). These sample values define an application running in a Wampserver test enviromment on Windows, for example. All of these values tend to change when moving the package to a live server.

    // CONFIG #HOST: set this to the hostname by which URLs will access this application  (e.g., 'http://jotsom.com')
    define('SERVERNAME', 'http://localhost/readx.ml');
    
    // Resource names
    // (on Linux, recommend placing the database outside the web root. In this case, the .etc folder for linux, your own choice for windows)
    //$dbPath = "../../etc/ctdug.db"; // for Linux
    $dbPath = '../../sqlite/groups.db'; // for windows
    
    // (on Linux, the expedita services require this if the dita plugin has not also been installed and activated)
    // (on Windows,  define this environment variable and reboot)
    //$xmlcatalogFile = "../../etc/xml/catalog";
    //putenv('XML_CATALOG_FILES='.$xmlcatalogFile);


### Define production-level behaviors (Must do!)

In file `expedita/runtime.php`, adjust these settings as needed. They are "deep" in the sense that they apply to any application you might run in your production environment.

    // DEEP CONFIG #TIME ZONE: Set per the zone for keying time-based services (cache age, cron jobs, comment timestamps etc.)
    date_default_timezone_set('UTC'); 

    // DEEP CONFIG #ERRORS: Use TRUE when deploying for production use; use FALSE to allow dev messages to show.
    define('IN_PRODUCTION', FALSE); 

**For developer consideration:** Should these values be moved out to the `serverconfig.php` file for ease of setting, and to obviate need to edit the core package at all?


### Define the application (May need to do; read before dismissing)

These constants let you manage where you want to place independent parts of the full expeDITA package. For example, you may wish to access themes from an off-root location or rename the `Vendor` folder. **For a default installation in the resolved path root (i.e., in either the server root or add-on domains), no changes are necessary.**

    // CONFIG #XPD_PATH: Set this to the nested folder path up to the system folder.
    // Normally not changed; this folder holds the code that defines expedita function.
    // 'expedita' is reserved; it cannot be used as a group name due to rewrite path conflicts!
    define('XPD_FOLDER', 'expedita'); 
    define('XPD_PATH', XPD_FOLDER.'/'); // can use ../ to relocate the core tools
    
    // CONFIG #APP_OFFSET: Set this to the offset of the installed Application folder
    // Note: avoid using folder names that are protected or same as group names (hack vector: need to vet names against whitelist)
    // Use null '' if installed in server root.
    define('APP_OFFSET', '');
    
    // The REV_OFFSET value directs the runtime to use the local router.php file.
    define('REV_OFFSET', ''); // can use ../{example} to point to different router
    
    // CONFIG #APP_FOLDERNAME: Set this to the folder name of the installed application
    // NOTE: these values MUST match the case used in dev URLs (due to segment matching in router to remove app_path).
    // When the URL is redirected to bypass the add-on domain name, the issue goes away (no more actual segment to remove).
    define('APP_FOLDERNAME', 'readx.ml');
    // Set the path to the application folder (not including the foldername).
    define('APP_PATH', '');// include '/' if adding a folder name.
    
    // CONFIG #BASE_URL(optional): .domain plus url path we need to pass to all relative addresses (exposed here for custom cases)
    define('BASE_URL',  SERVERNAME.'/'.APP_PATH);
    
    /* ======== Now we declare where to find resources that the application will need: ======== */
    
    // CONFIG #APP: set these values to the relative names and offset of App folder outside of pkg (fully unused yet? deprecated!)
    $xpdOffset = APP_OFFSET.'';
    $xpdDir = 'expedita';
    
    // CONFIG #CONTENT: set these values to the relative names and offset of Content folder outside of pkg
    $contentOffset = APP_OFFSET.'';
    $contentDir = 'Content';
    
    // CONFIG #THEMES: set these values to the relative names and offset of Theme folder outside of pkg
    $themesOffset = APP_OFFSET.'';
    $themesDir = 'Themes';
    
    // CONFIG #VENDOR: set these values to the relative names and offset of Vendor folder outside of pkg
    $vendorOffset = APP_OFFSET.'';
    $vendorDir = 'Vendor';


### Define the expeDITA installation (Optional, dev interface)

Constants and global variables represent stateful data in an operating expeDITA system. The `expedita/inc` folder contains file `xpdconfig.php` where many defaults are defined. Intended mainly for helping developers to customize new applications.

### Review the .htaccess file

Ensure that your business security rules are adequately represented in this file. The default version sets up caching for CSS and other theme-specific artifacts and maps all content requests through index.php (front controller model).

### Review the robots.txt file

Standard considerations.

### Install your preferred favicon file(s)

Favicon files are best placed in the root folder of your application. These files are named in your group's _prefs.php file (since the file extensions may be different than standard .ico!). If you support several groups from a common code base, you may put each group's favicon in its group folder and redirect the path by $groupName in the favicon filepath.