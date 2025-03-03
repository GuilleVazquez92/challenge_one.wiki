# API - Manejo de Errores

| Código de Estado | Descripción | Causa Común | Ejemplo de Respuesta |
|------------------|-------------|-------------|----------------------|
| 400              | Solicitud incorrecta | Filtros no válidos o mal formateados en la solicitud | `{ "error": "Error in filters: Please check that the fields are correct." }` |
| 404              | No encontrado | El recurso con el ID proporcionado no fue encontrado | `{ "error": "The resource with ID {id} was not found." }` |
| 500              | Error interno del servidor | Error inesperado al recuperar o manipular los recursos | `{ "error": "Error retrieving the resource: {mensaje del error}" }` |

## Detalles de los Errores:

1. **InvalidFiltersException** (Código 400):
   - Descripción: Ocurre cuando los filtros proporcionados en la solicitud son inválidos o mal formateados.
   - Causa común: Campos de filtros incorrectos o faltantes.
   - Respuesta de ejemplo:
     ```json
     {
       "error": "Error in filters: Please check that the fields are correct."
     }
     ```

2. **NotFoundException** (Código 404):
   - Descripción: Ocurre cuando no se encuentra un recurso con el ID proporcionado.
   - Causa común: El recurso solicitado no existe en la base de datos.
   - Respuesta de ejemplo:
     ```json
     {
       "error": "The resource with ID {id} was not found."
     }
     ```

3. **InternalErrorException** (Código 500):
   - Descripción: Ocurre cuando se encuentra un error interno inesperado durante la ejecución del servicio.
   - Causa común: Errores generales durante la creación, actualización, eliminación o recuperación de recursos.
   - Respuesta de ejemplo:
     ```json
     {
       "error": "Error retrieving the resource: {mensaje del error}"
     }
     ```

## Notas:
- El código **400** se usa cuando los filtros en la solicitud no son válidos.
- El código **404** se usa cuando no se encuentra el recurso con el ID proporcionado.
- El código **500** es un error genérico que ocurre cuando hay problemas internos del servidor, como excepciones no controladas en la lógica de negocio.
