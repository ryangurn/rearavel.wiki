# settings rest api

## desires
1. crud endpoints for accessing settings
2. categorization of settings

## descriptions
**Work in progress**

## data model

### settings categories
**Word in progress**

### settings
**Word in progress**

## endpoints

### settings categories
Here are very tentative ideas for what the endpoints could look like, these will be extended as the data model becomes more clear.

|CRUD|TYPE|URI|DESCRIPTION|
|--|--|--|--|
| _READ_ | **GET** | `api/settings/categories` | read all categories of settings that exist (possibly paginated) |
| _READ_ | **GET** | `api/setting/categories/{id}` | read information about a specific category that exists |
| _CREATE_ | **POST** | `api/setting/categories` | create a category of settings for future use |
| _UPDATE_ | **PUT** | `api/setting/categories/{id}` | update a specific categories currently stored information |
| _DELETE_ | **DELETE** | `api/setting/categories/{id}` | delete a specific category and all associated settings |


### settings endpoints
|CRUD|TYPE|URI|DESCRIPTION|
|--|--|--|--|
| _READ_ | **GET** |`api/settings` | read all settings that exist (possibly paginated) |
| _READ_ | **GET** | `api/settings/{setting}` | read currently stored information for a specific setting |
| _READ_ | **GET** | `api/settings/category/{category}` | read all settings that are in a specific category (possibly paginated) |
| _CREATE_ | **POST** | `api/settings/category/{category}` | create a new setting, and store it within a specific category |
| _UPDATE_ | **PUT** | `api/settings/{setting}` | update a specific settings currently stored information |
| _DELETE_ | **DELETE** | `api/setting/{setting}` | delete a specific setting  |
