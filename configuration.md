You can override some of the default configuration via your `config/app_local.php` or `config/app.php`. 

````
/**
 * Configuration for the Assets Plugin
 */
'AssetsPlugin' => [
    'AssetsTable' => [
        'DisplayField' => 'title',
        'Behaviors' => [],
    ],
    'ImageAsset' => [
        // driver can be 'imagick' or 'gd'
        'driver' => 'gd'
    ],
]
````
