# API Endpoints

## Autenticación

| Método | Ruta          | Descripción | Campos Requeridos | Requiere Autenticación |
|--------|--------------|-------------|-------------------|------------------------|
| POST   | `/api/register` | Registra un nuevo usuario | `name` (string), `email` (string), `password` (string) | No |
| POST   | `/api/login`    | Inicia sesión y devuelve un token | `email` (string), `password` (string) | No |
| POST   | `/api/v1/logout` | Cierra sesión (requiere autenticación) | - | Sí |

## Autores

| Método | Ruta               | Descripción | Campos Requeridos | Requiere Autenticación |
|--------|--------------------|-------------|-------------------|------------------------|
| GET    | `/api/v1/authors`  | Obtiene la lista de autores | - | Sí |
| POST   | `/api/v1/authors`  | Crea un nuevo autor | `name` (string), `birthdate` (date), `nationality` (string) | Sí |
| GET    | `/api/v1/authors/{id}` | Obtiene los detalles de un autor | - | Sí |
| PUT    | `/api/v1/authors/{id}` | Actualiza un autor | `name` (string), `birthdate` (date), `nationality` (string) | Sí |
| DELETE | `/api/v1/authors/{id}` | Elimina un autor | - | Sí |

## Libros

| Método | Ruta             | Descripción | Campos Requeridos | Requiere Autenticación |
|--------|----------------|-------------|-------------------|------------------------|
| GET    | `/api/v1/books` | Obtiene la lista de libros | - | Sí |
| POST   | `/api/v1/books` | Crea un nuevo libro | `title` (string), `isbn` (string único), `author_id` (integer) | Sí |
| GET    | `/api/v1/books/{id}` | Obtiene los detalles de un libro | - | Sí |
| PUT    | `/api/v1/books/{id}` | Actualiza un libro | `title` (string), `isbn` (string único), `author_id` (integer) | Sí |
| DELETE | `/api/v1/books/{id}` | Elimina un libro | - | Sí |

## Manejo de Errores

| Método | Ruta          | Descripción |
|--------|--------------|-------------|
| -      | Cualquier otra ruta | Retorna un error 404 si la ruta no existe |

- isbn debe ser único para cada libro.
- Los endpoints de actualización (PUT) requieren todos los campos para actualizar correctamente.
- Cuando se elimina un registro de autor, automáticamente elimina los registros de libros que tiene como author_id el autor eliminado 
---

📌 **Notas:**
- Todas las rutas protegidas requieren autenticación con un token Bearer en el header:  
  ```json
  {
    "Authorization": "Bearer {token}"
  }
