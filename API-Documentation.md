# API Endpoints

## Autenticación

| Método | Ruta          | Descripción | Campos Requeridos |
|--------|--------------|-------------|-------------------|
| POST   | `/api/register` | Registra un nuevo usuario | `name` (string), `email` (string), `password` (string), `password_confirmation` (string) |
| POST   | `/api/login`    | Inicia sesión y devuelve un token | `email` (string), `password` (string) |
| POST   | `/api/v1/logout` | Cierra sesión (requiere autenticación) | - |

## Autores

| Método | Ruta               | Descripción | Campos Requeridos |
|--------|--------------------|-------------|-------------------|
| GET    | `/api/v1/authors`  | Obtiene la lista de autores | - |
| POST   | `/api/v1/authors`  | Crea un nuevo autor | `name` (string), `birthdate` (date), `nationality` (string) |
| GET    | `/api/v1/authors/{id}` | Obtiene los detalles de un autor | - |
| PUT    | `/api/v1/authors/{id}` | Actualiza un autor | `name` (string), `birthdate` (date), `nationality` (string) |
| DELETE | `/api/v1/authors/{id}` | Elimina un autor | - |

## Libros

| Método | Ruta             | Descripción | Campos Requeridos |
|--------|----------------|-------------|-------------------|
| GET    | `/api/v1/books` | Obtiene la lista de libros | - |
| POST   | `/api/v1/books` | Crea un nuevo libro | `title` (string), `isbn` (string único), `author_id` (integer) |
| GET    | `/api/v1/books/{id}` | Obtiene los detalles de un libro | - |
| PUT    | `/api/v1/books/{id}` | Actualiza un libro | `title` (string), `isbn` (string único), `author_id` (integer) |
| DELETE | `/api/v1/books/{id}` | Elimina un libro | - |

## Manejo de Errores

| Método | Ruta          | Descripción |
|--------|--------------|-------------|
| -      | Cualquier otra ruta | Retorna un error 404 si la ruta no existe |

- isbn debe ser único para cada libro.
- Los endpoints de actualización (PUT) requieren todos los campos para actualizar correctamente.
---

📌 **Notas:**
- Todas las rutas protegidas requieren autenticación con un token Bearer en el header:  
  ```json
  {
    "Authorization": "Bearer {token}"
  }
