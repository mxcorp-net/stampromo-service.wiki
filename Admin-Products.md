# Get Products
**Functional Overview** \
<span style="color:red">**ACCESS ONLY BY ADMIN USERS**</span>

> This endpoint brinks back all the products match with filters 

**Base URL**
> **Dev**: /admin/products \
> **Stg**: \
> **Prd**: http://service.stampromo.net/api/admin/products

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
http://service.stampromo.net/api/store/products?page=1&search=text
```

**Sample Response**
```json
[
	pending
]
```