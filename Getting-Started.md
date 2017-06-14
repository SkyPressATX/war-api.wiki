Once you have the WAR API plugin downloaded & activated you will want to start creating your own custom data models, and configuring the default options.

## Custom Plugin
You must create a new plugin which will house all of your custom data model definitions, as well as configuration. 

## Default Config
```
return [
    'api_name' => 'war',
    'api_prefix' => 'wp-json',
    'admin_toolbar' => false,
    'user_roles' => [],
    'version' => 1,
    'permalink' => '/posts/%postname%/',
    'category_base' => 'category'
];
```

## Changing The Config
To change the config just pass an array back to the `add_config` method.
```
$war_api = new War_Api();
$war_api->add_config( [ 
    'api_prefix' => 'new_prefix',
    'api_name'   => 'new_name',
    'version'    => 1
]);
```