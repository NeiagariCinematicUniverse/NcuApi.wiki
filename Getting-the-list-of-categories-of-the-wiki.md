To get the list of categories available in the wiki, you should make a call to the route
```
GET api/list_categories
```
This will read the server's folder containing the category files and return a list of small json objects containing the name, the links and the list of pages of the category.

# Route infos
## Authorizations
This route is accessible with no authentication at all.

## Parameters
### Mandatory
There are no mandatory parameters to give for this route.

### Optional
There are no optional parameters to give for this route.

## Request body
As a GET request, the body should remain empty.

### Response
When successful, this route should return a 200 HTTP code.
This is how the body of the response will look:
```json
[
    {
        "name": "Category_name1",
        "links": "<links of the category>",
        "pages": 
        [
            "File_name1",
            "File_name2"
        ]
    },
    {
        "name": "Category_name2",
        "links": "<links of the category>",
        "pages":
        [
            "File_name1",
            "File_name3"
        ]
    }
]
```
> Note that the `"File_name1"` appearing twice is not a mistake, but there to let you see that pages might belong to multiple categories (this is a many to many relation).