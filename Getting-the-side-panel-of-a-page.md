To get the side panel of any page, you should make a call to the route
```
GET api/side/{pageName}
```

This will try to read a file named `{pageName}.md` in the server's folder containing the side panels. If the file is found, then its content will be returned in a json object.

# Route infos
## Authorizations
This route is accessible with no authorization at all.

## Parameters
### Mandatory
| **Parameter** | **Data type** | **Description** | **Example** |
|---------------|---------------|-----------------|-------------|
| `pageName`    | `string`      | The name of the page for which we want the side panel. If it contains spaces, they should be replaced by underscores. | `File_Name1` |

### Optional
There are no optional parameters to give for this route.

## Request body
As a GET request, the body should remain empty.

## Response
When "successful", this route returns a 200 or a 204 HTTP code. The 204 code means that the side panel wasn't found, however this is not an error, as in the design of the app, it is possible for a page not to have a side panel.  
When it is a 200 code, the response body will look something like:
```json
{
    "markdown": "### Section\nSidepanel content ...."
}
```