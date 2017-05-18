Base on Laravel RESTful resource controller

**UserController**

| Description         | Route             | Controller's method | Verb   |
|---------------------|-------------------|---------------------|--------|
| List all users view | /users            | index               | GET    |
| Create user view    | /users/create     | create              | GET    |
| Save user           | /users            | store               | POST   |
| Get user            | /users/{id}       | show                | GET    |
| Edit user view      | /users/{id}/edit  | edit                | GET    |
| Update user         | /users/{id}       | update              | POST   |
| Delete user         | /users/{id}/delete| destroy             | GET    |