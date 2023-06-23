To check whether the current user is allowed to perform any given action, one's client need to send to the API the validation string, that is a key of 256 randomly generated characters.
That is the purpose of this route:
```
POST - api/check_id
```

# Route infos
## Authorizations
This route requires the user to send a key to the API. This key, as discussed earlier, is 256 characters long and generated completely randomly. It is changed every six months to ensure it isn't cracked.

## Parameters
### Mandatory
There are no mandatory parameters to give for this route.

### Optional
There are no optional paramaters to give for this route.

## Request body
This is what the request body will look like:
```json
{
    "validationString": "<authentication key>"
}
```
- `validationString`: This will be compared with the key stored locally on the server (after encryption) to see if the user is allowed to send modifications.

## Response
When successful, this route returns a 204 HTTP code. If the authentication fails, it will return a 401 (Unauthorized) code. In any case, it won't return a body.
