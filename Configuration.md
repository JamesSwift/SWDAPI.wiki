# Configuring SWDAPI

## Global Settings

### methodSrcRoot - _Optional_
Defines an optional prefix applied to any method [src](#src---required) definitions. This allows you to place your application logic in a separate directory from SWDAPI.

    "settings": {
        "methodSrcRoot": "/var/www/api"
    }



## Defining methods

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



