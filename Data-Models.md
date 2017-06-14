Data Models are custom data that you can easily create and access via API. Creating a new data model is easy, and creation automatically creates all CRUD endpoints.

# Defining a new model
A new data model structure:
```
[
    'name' => 'human',
    'access' => null,
    'params' => [],
    'assoc' => [],
    'pre_data' => [ $this, 'before_data_human_filter' ],
    'pre_return' => [ $this, 'before_return_human' ],
]
```  
* __name__ - The name of your data model
* __access__ - Access control for data model, accepted __null__, __true__, __false__
* __params__
* __assoc__
* __pre_data__
* __pre_return__
  
## Access

## Params

## Assoc

# Initializing Data Model
`$war_api` is defined in our custom plugin, see <https://github.com/SkyPressATX/war-api/wiki/Getting-Started>
```
// $models should be an array of data models
$war_api->add_models( $models ); 
```
