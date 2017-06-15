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
You can `SideLoad` associated data easily by just adding `SideLoad=true` into your query URL  
For example if you have 2 data models, `pets`, and `humans` and wanted to load all pets belonging to human 1  
```yourdomain.com/api/v1/humans/1?sideLoad=true```
and you will get the full object for every pet that human with ID 1 has.  
  
This is similar to the default WordPress REST API `_embed`

## SideSearch
`SideSearch` is another URL parameter that you can add into your Query, it helps you search through data. Taking the same pets & humans example, if you wanted to search for all humans, and include pets with type dog:  
```yourdomain.com/api/v1/humans?sideSearch=type:eq:dog```  
This will return all humans, and include all pets that have type dog