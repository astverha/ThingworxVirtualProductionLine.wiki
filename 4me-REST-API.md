# 4me documentation
[4me developer documentation](https://developer.4me.com/)

# Postman
## Set Up
* URL: https://savaco-iot.4me.qa/v1
* params:
  * api_token: xxxxxxxxxxxxxxxxxxxxxxxxx
* Headers:
  * Accept: application/json
  * Content-Type: application/json

![Postman setup screenshot](https://github.com/ddvlanck/ThingworxVirtualProductionLine/blob/master/documentation/postmanSetupScreenshot.png)

## Requests
### Get Requests
`GET /v1/requests` - Get all requests.  
`GET /v1/requests/open` - Get all open requests (status != completed).

### Get Specific Request
`GET /v1/requests/:id` - Get the request with id ':id'.

### Post Request
`POST /v1/requests` - Post a request with a JSON body. See example below (only required fields, visit 4me documentation for all fields).

```JSON
{
    "category": "compliment",
    "created_by": "1637296",
    "requested_by": "1637296",
    "requested_for": "1637296",
    "subject": "Testing creation",
    "team": "9677",
    "member": "1637296"
}
```

## Configuration Items
### Get Configuration Items
`GET /v1/cis` - Get all Configuration Items.  
`GET /v1/requests/:id/cis` - Get all Configuration Items linked to a specific request.