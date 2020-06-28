This section will be dedicated to description of implemented APIs and designated use-cases of every each of them.

# Content Controller

* api/content/get
* api/content/getlist

## api/content/get

URL: {CMS_HOST}/api/content/get

Query parameters:

| type   | name        | required | description |
| ------ | ----------- | -------- | ----------- |
| string | id          | yes      | id of content to retrieve |
| string | contentType | yes      | type of content to retrieve |
| bool   | published   | no       | null - search both published and not published contents; true - only published; false - only unpublished |

Result: [ContentItemIndex](https://github.com/Ujinjinjin/OrchardCoreModule.WebApi/wiki/Types#contentitemindex)

Description: retrieve content by ID and its type from CMS

## api/content/getlist

URL: {CMS_HOST}/api/content/getlist

Query parameters:

| type     | name        | required | description |
| -------- | ----------- | -------- | ----------- |
| string   | contentType | yes      | type of content to retrieve |
| DateTime | dateFrom    | no       | retrieve content that updated after specified date |
| bool     | published   | no       | null - search both published and not published content; true - only published; false - only unpublished |
| bool     | isDeleted   | no       | null - search both deleted and not deleted content; true - only deleted; false - only not deleted |

Result: IList<[ContentItemIndex](https://github.com/Ujinjinjin/OrchardCoreModule.WebApi/wiki/Types#contentitemindex)>

Description: Retrieve list of content items from CMS by filter

# Synchronization controller

* api/sync/getcallbacklist

## api/sync/getcallbacklist

URL: {CMS_HOST}/api/sync/getcallbacklist

Query parameters:

| type     | name        | required | description |
| -------- | ----------- | -------- | ----------- |
| DateTime | dateFrom    | no       | retrieve content that updated after specified date |
| bool     | published   | no       | null - search both published and not published content; true - only published; false - only unpublished |

Result: IList<[CallbackData](https://github.com/Ujinjinjin/OrchardCoreModule.WebApi/wiki/Types#callbackdata)>

Description: Retrieve list of content 'change callbacks'. Require additional configuration for advanced synchronization
