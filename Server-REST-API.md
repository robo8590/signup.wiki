## Sign Up

### Endpoint:
POST /sign-up

### Request:
|Field|Type|Description|
|:-|-|-|
|firstName|String|The first name of the user. It is empty if the first name is nil.|
|email|String|The email of the user.|
|password|String|The password of the user|
|website|String|The website url of the user. It is empty if the website is nil.|

### Response:
```
{
   "statusCode": [statusCode],
   "message": [message]
}
```
|Field|Type|Description|
|:-|-|-|
|statusCode|Int|0: Success<br/> 1: Email is already in use<br/> 2: Internal error<br/> 3: Email is invalid <br/> 4: Password is invalid <br/> 5: First name is invalid<br/> 6: Website is invalid|
|message|String|The message from server.|