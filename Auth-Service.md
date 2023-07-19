# Authentication API

### User Login
**Functional Overview**
This Endpoint allows the user to authenticate using their email and password

**Base URL**
* Dev: /auth/login
* Stg: 
* Prd: http://service.stampromo.net/api/auth/login

**Specifications**
* Method: POST
* Patter: SYNC
* Security: Anonymous
* Request Content-Type: JSON
* Response Content-Type: JSON

**Sample Request**
```json
{
	"email":"pedro@mxcorp.com",
	"password":"*********",
}
```

**Sample Response**
```json
{
	"token": "eyJ0eXAiOiJKV1Qi ....",
	"expires_in": 3600,
	"user": {
		"id": 1,
		"first_name": "Pedro",
		"last_name": "Luna",
		"email": "pedro@mxcorp.com",
		"status": "1",
		"email_verified_at": null,
		"created_at": null,
		"updated_at": null
	}
}
```

### ... next