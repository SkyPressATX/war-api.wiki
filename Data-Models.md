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
* __params__ - Accepts string of `type` or an array with arguments
* __assoc__ - 
* __pre_data__ - 
* __pre_return__ - 
  
## Access

## Params
The __WAR API__ can detect & validate the following types:
* string
* text
* integer
* date
* date_time
* bool
* email
* object
* array

### Param Config Args
* `type` - set the type of the parameter
* `default` - set the default value to be sent to the API if one is not given
* `required` - set whether or not the parameter is required
* `options` - array of acceptable values for the parameter

## Assoc
Assoc or association associates one data model to the other it is an `array`
```
[data_model] => [ 
    'assoc' => [relationship],
    'bind'  => [param]
```
* __data_model__ => (string) should match the name the data model you are building the relationship to
* __relationship__ => (string) either `one` or `many` 
* __param__ => (string) the parameter you want to bind to in that data model 

## Data Model with Association Example
In this model `items` we are associating it to `one` data model named `group` bound by `name`
```
[
    'name' => 'items',
    'access' => null,
    'params' => [
        'group' => [
            'type'     => 'string',
            'required' => true,
        ]
    ],
    'assoc' => [
        'group' => [
            'assoc' => 'one',
            'bind'  => 'name'
        ]
],
```

# Initializing Data Model
`$war_api` is defined in our custom plugin, see <https://github.com/SkyPressATX/war-api/wiki/Getting-Started>
```
// $models should be an array of data models
$war_api->add_models( $models ); 
```
