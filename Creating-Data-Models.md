Data Models are custom data that you can easily create and access via API. Creating a new data model is easy, and creation automatically creates all CRUD endpoints.

# Defining a new model
A new data model structure:
```
[
    'name'         => 'human',
    'table_prefix' => 'human_',
    'access'       => null,
    'params'       => [],
    'assoc'        => [],
    'pre_data'     => [ $this, 'before_data_human_filter' ],
    'pre_return'   => [ $this, 'before_return_human_filter' ],
    'callback'     => []
]
```  
* __name__ - The name of your data model
* __table_prefix__ - Overrides the default table prefix addition, which is the API name in the config
* __access__ - Access control for data model, accepted __null__, __true__, __false__, __user_cap__ (string)
* __params__ - Accepts string of `type` or an array with arguments
* __assoc__ - 
* __pre_data__ - 
* __pre_return__ - 
* __callback__ - Allows for use of custom methods for each CRUD endpoint.
  
## Access
Access defines out how accessible your new endpoint(s) will be for the data model, it accepts
* `null` - no validation
* `false` - no current user needed, but nonce is (good for front end GET requests)
* `true` - current user logged in and authenticated
* user_cap (string) - using default WP capabilities to determine if user can access
  
You can pass in a single definition for all crud endpoints or pass in array for each:
```
'access' => null
- OR Per CRUD - 
'access' => [
    'create' => 'edit_users',
    'read'   => null,
    'update' => true,
    'delete' => 'edit_users',
]
```
All endpoints created default to `false` for data models. 

## Params
The __WAR API__ can detect & validate the following types:
* string
* text
* integer
* date
* date_time
* bool
* email
* array

### Param Config Args
* `type` - set the type of the parameter
* `default` - set the default value to be sent to the API if one is not given
* `required` - set whether or not the parameter is required
* `options` - array of acceptable values for the parameter
* `unique` - prevent multiple entries using the same identifier (creates a Primary Key for the table)

## Assoc
Assoc, or association, associates one data model to the other. It is an `array`
```
[data_model] => [ 
    'assoc' => [relationship],
    'bind'  => [param],
    'match' => [param]
]
```
* __data_model__ => (string) should match the name the data model you are building the relationship to
* __relationship__ => (string) either `one`, `many`, `mm` _(many to many)_ 
* Bind __param__ => (string) the parameter you want to bind to in This data model
* Match __param__ => (string) the parameter you want to match to in the associated data model

## Callback *Advanced*
Callback (array) allows for more flexibility in how each CRUD endpoint behaves. When declaring the callbacks for each CRUD Endpoint, any that are not declared will use the frameworks default method.

*Note: Using your own method means you are responsible for handling all aspects of the data, including table creation and data association. It is generally better to use the `pre_data` and `pre_return` filters.*
```
'callback' => [
    'create_item' => [custom_create_item_method],
    'read_items'  => [custom_read_items_method],
    'read_item'   => [custom_read_item_method],
    'update_item' => [custom_update_item_method],
    'delete_item' => [custom_delete_item_method]
]
```

## Data Model with Association Example
The Owners model binds it's "name" to the Pets Model's "owner", and vice versa.    
_Owners->name(bind) = Pets->owner(match)_    
AND    
_Pets->owner(bind) = Owners->name(match)_        
```
'owners' => [
    'name' => 'owners',
    'params' => [
        'name' => [ 'type' => 'string', 'required' => true, 'unique' => true ]
    ],
    'assoc' => [
        'pets' => [
            'assoc' => 'many',
            'bind'  => 'name',
            'match' => 'owner'
        ]
    ]
],
'pets' => [
    'name' => 'pets',
    'params' => [
        'name' => [ 'type' => 'string', 'required' => true, 'unique' => true ],
        'owner' => 'string'
    ],
    'assoc' => [
        'owners' => [
            'assoc' => 'one',
            'bind'  => 'owner',
            'match' => 'name'
        ]
    ]
]
```

# Initializing Data Model
`$war_api` is defined in our custom plugin, see <https://github.com/SkyPressATX/war-api/wiki/Getting-Started>
```
// $models should be an array of data models
$war_api->add_models( $models ); 
```
