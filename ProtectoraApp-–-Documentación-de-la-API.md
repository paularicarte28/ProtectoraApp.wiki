
#  ProtectoraApp – Documentación de la API

Bienvenido a la documentación de la API REST de **ProtectoraApp**, una aplicación para gestionar animales, adoptantes y adopciones en una protectora.

---

## 🔗 Endpoints de la API

###  `/animals`

| Método | Ruta           | Descripción                          |
|--------|----------------|--------------------------------------|
| GET    | /animals       | Obtener todos los animales           |
| POST   | /animals       | Registrar un nuevo animal            |
| PUT    | /animals/:id   | Editar un animal existente           |
| DELETE | /animals/:id   | Eliminar un animal                   |

**Ejemplo de cuerpo JSON (POST/PUT):**

```json
{
  "name": "Luna",
  "species": "Perro",
  "breed": "Labrador",
  "age": 3,
  "health": "Buena",
  "intake_date": "2025-06-01",
  "adopted": "N"
}
```

---

###  `/adopters`

| Método | Ruta            | Descripción                          |
|--------|------------------|--------------------------------------|
| GET    | /adopters        | Obtener todos los adoptantes         |
| POST   | /adopters        | Registrar un nuevo adoptante         |
| PUT    | /adopters/:id    | Editar un adoptante existente        |
| DELETE | /adopters/:id    | Eliminar un adoptante                |

**Ejemplo de cuerpo JSON (POST/PUT):**

```json
{
  "full_name": "Juan Pérez",
  "address": "Avenida Siempre Viva 123",
  "phone": "654987321",
  "email": "juan@example.com"
}
```

---

###  `/adoptions`

| Método | Ruta             | Descripción                           |
|--------|------------------|---------------------------------------|
| GET    | /adoptions       | Obtener todas las adopciones          |
| POST   | /adoptions       | Registrar una nueva adopción          |
| DELETE | /adoptions/:id   | Eliminar una adopción existente       |

**Ejemplo de cuerpo JSON (POST):**

```json
{
  "animal_id": 1,
  "adopter_id": 2,
  "adoption_date": "2025-06-18"
}
```

 Al registrar una adopción, el animal se marca automáticamente como adoptado (`"Y"`).

---

##  Validación

- Se utiliza **express-validator** en el backend para verificar los datos recibidos.
- Si hay errores, el servidor responde con un mensaje como este:

```json
{
  "errors": [
    { "msg": "El nombre completo es obligatorio" }
  ]
}
```

---

##  Postman

Puedes usar la siguiente colección para probar todos los endpoints de la API:

 [ProtectoraApp.postman_collection.json](https://github.com/paularicarte28/ProtectoraApp/blob/main/ProtectoraApp.postman_collection.json)

Incluye ejemplos de:

- Animales (GET, POST, PUT, DELETE)
- Adoptantes (GET, POST, PUT, DELETE)
- Adopciones (GET, POST, DELETE)

---

## Repositorio

Consulta el código fuente completo en:  
🔗 [https://github.com/paularicarte28/ProtectoraApp](https://github.com/paularicarte28/ProtectoraApp)
