# pages rest api

## desires
1. general page data including title, name, slug and administrative functions to be encapsulated in a simple CRUD api
2. module control (for panels, cards, etc) using simple CRUD api

## descriptions
**Work in progress**

## data model
the type will reference the laravel standard migration types that are built-in, in many cases, the size will be left blank if it is the default specified by the laravel type definitions (ie: string has a default size of 255).

### pages
|name|type|size|desc|
|--|--|--|--|
|id|id||pk|
|name|string||name of page|
|title|string||title to display on page|
|slug|string||slug to reference the page, hopefully for uri|
|timestamps|timestamps||created and updated at|

### pages modules
|name|type|size|desc|
|--|--|--|--|
|id|id||pk|
|page_id|foreignId||fk to relate with pages table|
|name|string||name of module|
|ui|longText||array of ui data|
|payload|longText||content to use|
|timestamps|timestamps||created and updated at|

## seeds
**Work in progress**

## endpoints
**Work in progress**

### pages
here are very tentative ideas for what the endpoints could look like, these will be extended as the data model becomes more clear.

|crud|type|uri|description|
these requests will not include information about associated to modules for pages.

|--|--|--|--|
| _read_ | **get** | `api/pages` |  read all pages that exist (possibly paginated) |
| _read_ | **get** | `api/pages/{id}` | read information about a specific page |
| _read_ | **get** | `api/pages/slug/{slugs}` | read information about specific pages |
| _create_ | **post** | `api/pages | create a page for future use |
| _update_ | **put** | `api/pages/{id}` | update a page currently stored |
| _delete_ | **delete** | `api/pages/{id}` | delete a specific page and all associated modules |
 

### pages modules
here are very tentative ideas for what the endpoints could look like, these will be extended as the data model becomes more clear.

|crud|type|uri|description|
|--|--|--|--|
