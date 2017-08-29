Getting data from the API is done as you normally would with the WordPress REST API. If you didn't specify an `api_prefix` in your config, then you will still use `yourdomain.com/wp-json` as the prefix.

## Namespace
Your namespace is defined by your config as `/[api_name]/v[version]` so for example I may have my config setup as:
```
[
    'api_name' => 'hiroy',
    'version' => 1
]
```
to access my custom data models I'd use `mydomain.com/wp-json/hiroy/v1` 

## Get All versus Get One
The WAR Framework automatically builds all of the CRUD Endpoints for each Data Model configured *(though really it should be CRRUD)*

* **C**reate One
* **R**ead All
* **R**ead One
* **U**pdate One
* **D**elete One

```yourdomain.com/wp-json/hiroy/v1/pets``` Will return an array of __All__ results of the pets data model.   
```yourdomain.com/wp-json/hiroy/v1/pets/1``` Where __1__ is the ID of the pet, will return an object for the pet with and ID of 1.

## Available URL Parameters
### Filter   
You can `filter` the results of the Read All Endpoint by using the `?filter` URL Param.   
The syntax is colon separated: ```?filter=<param>:<comparator>:<value>```   
Where `<comparator>` can be one of the following:

* `gt` Greater Than
* `gte` Greater Than or Equals
* `lt` Less Than
* `lte` Less Than or Equals
* `eq` Equals
* `neq` Does Not Equal
* `like` Is Like
* `nlike` Is Not Like
* `in` In
* `nin` Not In
* `null` Null
* `nnull` Not Null

`filter` is an `array` type parameter, so you can string your search together with a comma.   
```?filter=<param>:<comparator>:<value>,<param>:<comparator>:<value>```   

Example of `filter` URL Param   
```yourdomain.com/wp-json/hiroy/v1/pets?filter=age:gte:2,color:eq:brown```   
This would return all pets who's `age` is greater than or equal to 2, and has the `color` of brown.

### Order
You can change the results order of the Read All Endpoint by using the `?order` URL Param.   
Similar to the `?filter` Query, `?order` uses a colon separated syntax: ```?order=<param>:<direction>```   
Where `<direction>` can be either `asc` or `desc`.   
`order` is also an `array` type parameter, so you can structure your results based on multiple conditions:

Example of `order` URL Param   
```yourdomain.com/wp-json/hiroy/v1/pets?order=age:desc,name:asc```   
This would return all pets ordered first by `age` descending (oldest first), and then by `name` ascending (A - Z).

### Limit
The `limit` URL Param allows you to limit the number of returning results. By default, this is set at 10, however you can use the `limit` key in your custom configuration. Additionally you can directly pass in a `limit` value in your Query.

Example of `limit` URL Param   
```yourdomain.com/wp-json/hiroy/v1/pets?limit=2&order=age:desc```   
This will return 2 pets, ordered by `age` descending (IE: the 2 oldest pets)

### Page
The `page` URL Param allows you to offset the results returned based on which "page" you wish to see. The default value for `page` is 1.   

Example of `page` URL Param   
```yourdomain.com/wp-json/hiroy/v1/pets?limit=2&order=age:desc&page=2```   
This will return 2 pets, ordered by `age` descending, skipping the first 2 oldest pets.   
* The logic for `page` is to offset the results based on `<page number> * <limit number>` 
* `?page=1&limit=10` evaluates to: Get results 1 - 10 results *(1 X 10 = 10)*
* `?page=2&limit=10` evaluates to: Get results 11 - 20 results *(2 X 10 = 20)*

### SideLoad
You can `sideLoad` associated data into the results of the Read All easily by just adding `sideLoad=true` into your query URL

*The Read One Endpoint will `sideLoad` associated data by default, manually passing `sideLoad` to `false` will prevent this on that request*

For example if you have 2 data models, `pets`, and `humans` and wanted to load all pets belonging to all humans  
```yourdomain.com/wp-json/hiroy/v1/humans?sideLoad=true```   
and you will get the full object for every pet that each human is associated with.  
  
This is similar to the default WordPress REST API `_embed`

### SideSearch
`sideSearch` is another URL parameter that you can add into your Query, it helps you search through your `many` type associated data. It's syntax is similar to the `filter` URL Param.

*If `sideSearch` is used, `sideLoad` is automatically set as `true`. You don't have to pass both parameters together.*

Taking the same pets & humans example, if you wanted to search for all humans, and include associated pets with type dog:   
```yourdomain.com/wp-json/hiroy/v1/humans?sideSearch=type:eq:dog```   
This will return all humans, and include all associated pets that have the type dog.

`sideSearch` is an `array` parameter type, so you can string several searches together:   
```yourdomain.com/wp-json/hiroy/v1/humans?sideSearch=type:eq:dog,color:eq:brown```   
This will return all humans, and include all associated pets that have the type dog, __and__ the color brown.  
*(There is not an option for __or__ searches)*

`sideSearch` is also capable of handling Data Models with multiple `many` association types:   
```yourdomain.com/wp-json/hiroy/v1/humans?sideSearch=pets:type:eq:dog,cars:color:eq:red```   
This will return all humans, and include all associated pets that have the type dog, as well as all associated cars that have the color red.   
*(If you have multiple `many` associations, and do not specify the data model in your `sideSearch`, then the same filter will be applied to all `many` associations.)*

Lastly, `sideSearch` can be used on an Individual Item to search through it's `many` associated data:   
```yourdomain.com/wp-json/hiroy/v1/humans/1?sideSearch=pets:type:eq:dog,cat:color:eq:red```   
This will return a Human with `id` of 1, and include all associated pets that have the type dog, and all associated cars that have the color red.

### SideLimit
Similar to the available `limit` parameter, `sideLimit` provides a way for limiting the number of associated records returned.     
```yourdomain.com/wp-json/hiroy/v1/humans?sideLoad=true&sideLimit=3```     
This will return all humans, as well as up to 3 records from any `many` associated Data Models.