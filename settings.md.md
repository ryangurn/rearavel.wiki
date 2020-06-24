# settings rest api

## desires
1. crud endpoints for accessing settings
2. categorization of settings

## descriptions
**work in progress**

## data model

### settings categories
**work in progress**
|name|type|size|desc|
|--|--|--|--|


### settings
**work in progress**
|name|type|size|desc|
|--|--|--|--|


## seeds
The `settings categories` table will need to be seeded with some initial values for default categories that can exist. 
The `settings` table might need to be seeded depending on use, and could possibly be dynamic depending on the desired feature set for the user. 

## endpoints

### settings categories
here are very tentative ideas for what the endpoints could look like, these will be extended as the data model becomes more clear.

|crud|type|uri|description|
|--|--|--|--|
| _read_ | **get** | `api/settings/categories` | read all categories of settings that exist (possibly paginated) |
| _read_ | **get** | `api/setting/categories/{id}` | read information about a specific category that exists |
| _create_| **post** | `api/setting/categories` | create a category of settings for future use |
| _update_ | **put** | `api/setting/categories/{id}` | update a specific categories currently stored information |
| _delete_| **delete** | `api/setting/categories/{id}` | delete a specific category and all associated settings |


### settings endpoints
|crud|type|uri|description|
|--|--|--|--|
| _read_ | **get** |`api/settings` | read all settings that exist (possibly paginated) |
| _read_ | **get** | `api/settings/{setting}` | read currently stored information for a specific setting |
| _read_ | **get** | `api/settings/category/{category}` | read all settings that are in a specific category (possibly paginated) |
| _create_| **post** | `api/settings/category/{category}` | create a new setting, and store it within a specific category |
| _update_ | **put** | `api/settings/{setting}` | update a specific settings currently stored information |
| _delete_ | **delete** | `api/setting/{setting}` | delete a specific setting  |
