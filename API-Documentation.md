# Welcome to the lms-java Wiki!

# API Documentation

## Base Path
api/v1

---

## Auth API
| Method | Endpoint                | Description              |
|--------|-------------------------|--------------------------|
| `POST` | `/api/v1/auth/login`     | User login              |
| `POST` | `/api/v1/auth/logout`    | User logout             |
| `POST` | `/api/v1/auth/register`  | User registration       |
| `POST` | `/api/v1/auth/refresh`   | Refresh auth token      |
| `GET`  | `/api/v1/auth/me`        | Get current user        |
| `PUT`  | `/api/v1/auth/updateMe`  | Update user profile     |

---

## User API (CRUD)
| Method  | Endpoint                        | Description              |
|---------|---------------------------------|--------------------------|
| `POST`  | `/api/v1/users`                 | Create a new user       |
| `GET`   | `/api/v1/users`                 | Get all users           |
| `GET`   | `/api/v1/users/{id}`            | Get a specific user     |
| `PUT`   | `/api/v1/users/{id}`            | Update a user           |
| `DELETE`| `/api/v1/users/{id}`            | Delete a user           |
| `POST`  | `/api/v1/users/change-password` | Change user password    |
| `GET`   | `/api/v1/users/username-exists?name=` | Check if username exists |

---

## Course API (CRUD)
| Method  | Endpoint             | Description              |
|---------|----------------------|--------------------------|
| `POST`  | `/api/v1/courses`    | Create a new course     |
| `GET`   | `/api/v1/courses`    | Get all courses         |
| `GET`   | `/api/v1/courses/{id}` | Get a specific course  |
| `PUT`   | `/api/v1/courses/{id}` | Update a course        |
| `DELETE`| `/api/v1/courses/{id}` | Delete a course        |

---

## Course Category API (CRUD)
| Method  | Endpoint               | Description               |
|---------|------------------------|---------------------------|
| `POST`  | `/api/v1/categories`   | Create a new category    |
| `GET`   | `/api/v1/categories`   | Get all categories       |
| `GET`   | `/api/v1/categories/{id}` | Get a specific category |
| `PUT`   | `/api/v1/categories/{id}` | Update a category       |
| `DELETE`| `/api/v1/categories/{id}` | Delete a category       |

---
