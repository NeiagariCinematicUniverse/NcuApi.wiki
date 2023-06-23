To delete a page from the wiki, you should make a call to the route
```
DELETE - api/delete/{pageName}
```
This will try to delete a file named `{pageName}.md` from the server's folder.

# Route infos
## Authorizations
This route requires the user to send a key to the API. This key is 256 characters long and generated completely randomly. It is changed every six months to ensure it isn't cracked.

## Parameters
### Mandatory
| **Parameter** | **Data type** | **Description**                                                                               | **Example**  |
|---------------|---------------|-----------------------------------------------------------------------------------------------|--------------|
| `{pageName}`  | `string`      | The name of the page to delete. If it contains spaces, they should be replaced by underscores | `File_Name1` |

## Optional
There are no optional parameters to give for this route.

## Request body
This is what the request body will look like:
```json
{
    "fileName": "File_Name1",
    "validationString": "<authentication key>"
}
```
- `fileName`: This will override the name given in the route, and will be used as the file name on the server.
- `validationString`: This will be compared with the key sotred locally on the server (after encryption) to see if the user is allowed to send modifications.

## Response
When successful, this route returns a 204 HTTP code. If the authentication fails, it will return a 401 (Unauthorized) code. In any case, it won't return any body.
