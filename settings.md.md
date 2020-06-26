# settings rest api

## desires
1. crud endpoints for accessing settings
2. categorization of settings

## descriptions
**work in progress**

## data model
the type will reference the laravel standard migration types that are built-in, in many cases, the size will be left blank if it is the default specified by the laravel type definitions (ie: string has a default size of 255).

### settings categories
|name|type|size|desc|
|--|--|--|--|
|id|id||pk|
|name|string||name of category|
|description|text||description for category|
|timestamps|timestamps||created and updated at|

### settings
|name|type|size|desc|
|--|--|--|--|
|id|id||pk|
|category_id|foreignId||fk for setting_categories|
|key|string||human identifier for quick access|
|payload|longText||stored data to retrieve|
|timestamps|timestamps||created and updated at|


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
| _read_ | **get** | `api/settings/key/{key,...}` | read stored information based on key reference|
| _read_ | **get** | `api/settings/category/{category}` | read all settings that are in a specific category (possibly paginated) |
| _create_| **post** | `api/settings/category/{category}` | create a new setting, and store it within a specific category |
| _update_ | **put** | `api/settings/{setting}` | update a specific settings currently stored information |
| _delete_ | **delete** | `api/setting/{setting}` | delete a specific setting  |

