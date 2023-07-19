# Get Products
**Functional Overview**
> This endpoint brings back all the products that match the filters

**Base URL**
>  **Dev**: /store/products \
>  **Stg**: \
>  **Prd**: http://service.stampromo.net/api/store/products

**Specifications**
> **Method**: GET \
> **Patter**: ASYNC \
> **Security**: JWT TOKEN \
> **Request Content-Type**: JSON \
> **Response Content-Type**: JSON

**Sample Request**
```html
http://service.stampromo.net/api/store/products?color=1
http://service.stampromo.net/api/store/products?color=1&page=2
http://service.stampromo.net/api/store/products?search=text&page=1
```

**Sample Response**
```json
faltan definciones 

[
	{
		"id": 3,
		"name": "Product Test 1",
		"description": "producto de prueba 1",
		"provider_id": 1,
		"provider": "TestProvider",
		"family_id": 1,
		"family": "TestFamily"
	},
	{
		"id": 3,
		"name": "Product Test 1",
		"description": "producto de prueba 1",
		"provider_id": 1,
		"provider": "TestProvider",
		"family_id": 1,
		"family": "TestFamily"
	},
]
```

# Product Details
**Functional Overview**
> This endpoint brings the details of a specific product

**Base URL**
> **Dev**: /store/products/{id} \
> **Stg**: \
> **Prd**: http://service.stampromo.net/api/store/products/{id}

**Specifications**
> **Method**: GET \
> **Patter**: ASYNC \
> **Security**: JWT TOKEN \
> **Request Content-Type**: JSON \
> **Response Content-Type**: JSON

**Sample Request**
```html
http://service.stampromo.net/api/store/products/1
```

**Sample Response**
```json
faltan definiciones

{
	"id": 3,
	"name": "Product Test 1",
	"description": "producto de prueba 1",
	"provider_id": 1,
	"provider": "TestProvider",
	"family_id": 1,
	"family": "TestFamily"
}
```