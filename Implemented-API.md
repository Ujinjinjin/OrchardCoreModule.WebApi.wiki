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

Result: IList<[ContentItemIndex](https://github.com/Ujinjinjin/OrchardCoreModule.WebApi/wiki/Types#contentitemindex)>

Description:

# Synchronization controller

* api/sync/getcallbacklist

## api/sync/getcallbacklist

URL: {CMS_HOST}/api/sync/getcallbacklist

Query parameters:

Result: IList<[CallbackData](https://github.com/Ujinjinjin/OrchardCoreModule.WebApi/wiki/Types#callbackdata)>

Description:
