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

## SideLoad
You can `sideLoad` associated data easily by just adding `sideLoad=true` into your query URL

*Individual Items `sideLoad` associated data by default*

For example if you have 2 data models, `pets`, and `humans` and wanted to load all pets belonging to all humans  
```yourdomain.com/wp-json/hiroy/v1/humans?sideLoad=true```   
and you will get the full object for every pet that each human is associated with.  
  
This is similar to the default WordPress REST API `_embed`

## SideSearch
`sideSearch` is another URL parameter that you can add into your Query, it helps you search through your `many` type associated data.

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