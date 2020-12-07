# Welcome to the simpleblog wiki!

## HEROKU URL
https://mighty-tundra-44465.herokuapp.com

***
## 1. USER
### REGISTER
---
METHOD POST (URL/register)

Request Header
> none

Request Body
> "fullName" : <br>
"email : <br>
"password : <br>
"gender" : <br>
"role" : <if untick in postman, by default will assign 2 as account role, if it ticked, assign 1 as administrator>

Response (200)
> token :

---

### LOGIN
---
METHOD POST (URL/login)

Request Header
> none

Request Body
>"email : <br>
"password : <br>

Response (200)
> token :

---

### GET USER AND ROLE
---
METHOD GET (URL/user)

Request Header
> none

Request Body
> none

Response (200)
> "id" : <br>
"userId" : <br>
"roleId" : <br>
"createdAt" : <br>
"updatedAt" : <br>
"user" : <data_user> <br>
"role" : <data_role>

---

## 2. ADMIN
### ADD ACCESS TO USER
---
METHOD POST (URL/admin/add/:id)

Request Header
> token

Request Body
> "accessId" : "input 1 for articleStore, 2 for articleAdminUpdate, 3 for articleOwnerUpdate"

Request Params
> id : <userId>

Response (201)
> "message" : "access granted!" <br>
"data" : <user_access_data>

---

### GET USER ACCESS BY ID
---
METHOD GET (URL/admin/user/:id)

Request Header
> token

Request Params
> id : <user_Id>

Response (200)
> "data" : <user_access_data>

---

### DELETE ACCESS IN USER
---
METHOD DELETE (URL/admin/delete/:id?query)

Request Header
> token

Request Params
> id : <user_Id>

Request Query
> "accessId" : <access_name>

Response (200)
> "message" : "access successfully deleted!"

---

## 3. ARTICLE
### CREATE ARTICLE
---
METHOD POST (URL/article/create)

Request Header
> token

Request Body
> "title" : <br>
"body" : 

Response (201)
> "message" : "Article created!" <br>
"data" : <article_data>

---

### UPDATE ARTICLE
---
METHOD PUT (URL/article/edit/:id)

Request Header
> token

Request Params
> id : <article_id>

Request Body
> "title" : <br>
"body" : 

Response (204)
> "Article updated!"

---

### GET ARTICLE BY ID
---
METHOD GET (URL/article/:id)

Request Header
> none

Request Params
> id : <article_id>

Response (200)
> "article" : <data_article>

---

### GET ARTICLE BY USER ID
---
METHOD GET (URL/article/user)

Request Header
> token

Request Body
> none

Response (200)
> "article" : <data_article>

---

## For roles and accesses data you can use db:seed:all or using this API below:

## 4. ROLE
### GET ROLE LIST
---
METHOD GET (URL/role)

Request Header
> none

Request Body
> none

Response (200)
> "name" : <role_name>

---

### ADD ROLE
---
METHOD POST (URL/role/add)

Request Header
> none

Request Body
> "name" : <role_name>


Response (200)
> "name" : <role_name>

---

### DELETE ROLE
---
METHOD DELETE (URL/role/delete/:id)

Request Header
> none

Request Params
> id : <role_id>

Response (200)
> "Successfully Deleted!"

---

## 5. ACCESS
### GET ACCESS LIST
---
METHOD GET (URL/access)

Request Header
> none

Request Body
> none

Response (200)
> "name" : <access_name>

---

### ADD ACCESSES
---
METHOD POST (URL/access/add)

Request Header
> none

Request Body
> "name" : <access_name>

Response (200)
> "name" : <access_name>

---

### DELETE
---
METHOD DELETE (URL/access/delete/:id)

Request Header
> none

Request Params
> id : <access_id>

Response (200)
> "name" : <access_name>

---