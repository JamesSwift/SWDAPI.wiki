General server configuration is usually done through a json file which is referenced when instantiating the `SWDAPI()` class, or after it is initiated by calling `loadConfig`. For example:

    $API = new \JamesSwift\SWDAPI\SWDAPI("exampleConfig.json");
    $API->loadConfig("anotherFile.json");

If you prefer, instead of passing a file-path, you can pass a `multi-dimensional array` containing the configuration. However, using a json file is preferred as it allows SWDAPI to optimise loading times significantly and touch the disk less often. This is achieved by validating and sanitising the configuration the first time it is loaded, hashing it, then writing it back to disk with an extra property `signedHash`. This allows SWDAPI to automatically detect if any changes have been made to the configuration, and if not it can skip the validation step entirely (which could otherwise be the most disk-intensive part of an api request).

Some additional configuration can also happen at run-time via one of the following commands:

    $API->registerCredentialVerifier();
    $API->registerSecurityFallback();
    $API->registerMethod();

## General Settings

### methodSrcRoot - _Optional_
Defines an optional prefix applied to any method [src](#src---required) definitions. This allows you to place your application logic in a separate directory from SWDAPI.

    "settings": {
        "methodSrcRoot": "/var/www/api"
    }

### db - _Optional_
    "settings": {
        "db": {
            "dsn": "mysql:host=localhost;dbname=swdapi",
            "user": "root",
            "pass": ""
        }
    }
An array/object defining the settings to connect to the MySQL database where nonces, tokens and other data is stored. The settings are essentially the connection information for php's `PDO` class. [You can read more specific details here.](http://php.net/manual/en/pdo.construct.php) 

### tokens - _Optional_
    "settings": {
        "tokens": {
            "maxExpiry": 2419200,
            "defaultExpiry": 172800,
            "maxTimeout": 86400,
            "defaultTimeout": 600
        }
    }
An array/object controlling the creation of tokens. Tokens are used by SWDAPI instead of transferring usernames and password with every request. They are issued when a user "logs in" to a session, or can be issued to an application. They contain a secret used in HMAC and are bound to a particular client. The following settings control their issuance:

`settings.tokens.maxExpiry` - _integar_ 
The maximum time **in seconds** from creation until the token expires. The client can request any expiry when creating a token, but it will not be allowed to exceed this value. 

`settings.tokens.defaultExpiry` - _integar_ 
The default time **in seconds** from creation until the token expires. If the client does not specify an expiry for their token, it will be given this value.

`settings.tokens.maxTimeout` - _integar_ 
The maximum time **in seconds** a token will remain valid after it was last used in a request. The client can request any timeout when creating a token, but it will not be allowed to exceed this value.

`settings.tokens.defaultTimeout` - _integar_ 
The default time **in seconds** for a token to remain valid after it was last used in a request. If the client does not specify an timeout for their token, it will be given this value.


***

## Defining Methods/Views

An example method definition:

    "methods": {
        "getPrivateAlbums": {
             "src": "albums/private.php", 
             "call": "api__getPrivateAlbums",
             "requireAuthorizedUser": true
        }
    }

### src - _Required_
Either a `string` or an `array of strings` defining php file(s) to be included when handling the api method call. You can use either relative or absolute paths. Use the [methodSrcRoot](#methodsrcroot---optional) global setting to define the starting directory.

### call - _Required_
A `string` defining the function to be executed when this api method is called. For example, if you had a file like this:
    
    <?php
    use \JamesSwift\SWDAPI\Response;
    
    function api__getPrivateAlbums($data, $authInfo){
        return new Response(200, "Hello ".$data['name']);
    }

You would set `"call": "api__getPrivateAlbums"` to reference it.


### requireAuthorizedUser - _Optional_
Type `boolean`. When set to true, SWDAPI checks `$authInfo['authorizedUser']` is set and is type `string` before allowing execution of [call](#call---required). This allows you to filter out requests that should require authorisation without the overhead of invoking the [call](#call---required) function. It is not intended to do any advanced user filtering. That is left up to your implementation. It simply acts as a basic authentication filter.

`$authInfo['authorizedUser']` is set at the time of request. For example:

    require "server/SWDAPI.php";
    $API = new \JamesSwift\SWDAPI\SWDAPI("exampleConfig.json");
    $API->request("api__getPrivateAlbums", 
                  "request data goes here",
                 ["authorizedUser"=>"fred"] //<-- It is left to your implementation to specify this variable if you wish
    );

