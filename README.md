# Proyecto JSON Server

API REST mockeada construida con [`json-server`](https://github.com/typicode/json-server) para simular un backend con datos de profesores, alumnos y cursos.

## Estructura

```
proyecto_json_server/
├── db.json              # Base de datos inicial
├── .db.json.tmp         # Cache generada por lowdb (no editar manualmente)
├── .gitignore
├── package.json
├── package-lock.json
└── node_modules/
```

> **Nota:** `json-server` usa `lowdb` por debajo. El archivo `.db.json.tmp` se genera automáticamente al levantar el servidor y almacena los datos en memoria. Las modificaciones hechas por POST/PATCH/PUT/DELETE se vuelcan al disco automáticamente.

## Requisitos

- Node.js >= 22.12.0
- npm

## Instalación y ejecución

```bash
cd proyecto_json_server
npm install
npm run start
```

El servidor se levanta en `http://localhost:3000`.

## Rutas disponibles

| Recurso    | Método | Endpoint            | Descripción                        |
|------------|--------|---------------------|------------------------------------|
| profesores | GET    | `/profesores`       | Listar profesores                  |
| profesores | GET    | `/profesores/:id`   | Obtener profesor por ID            |
| profesores | POST   | `/profesores`       | Crear profesor                     |
| profesores | PUT    | `/profesores/:id`   | Reemplazar profesor                |
| profesores | PATCH  | `/profesores/:id`   | Actualizar parcialmente            |
| profesores | DELETE | `/profesores/:id`   | Eliminar profesor                  |
| alumnos    | GET    | `/alumnos`          | Listar alumnos                     |
| alumnos    | GET    | `/alumnos/:id`      | Obtener alumno por ID              |
| alumnos    | POST   | `/alumnos`          | Crear alumno                       |
| alumnos    | PUT    | `/alumnos/:id`      | Reemplazar alumno                  |
| alumnos    | PATCH  | `/alumnos/:id`      | Actualizar parcialmente            |
| alumnos    | DELETE | `/alumnos/:id`      | Eliminar alumno                    |
| cursos     | GET    | `/cursos`           | Listar cursos                      |
| cursos     | GET    | `/cursos/:id`       | Obtener curso por ID               |
| cursos     | POST   | `/cursos`           | Crear curso                        |
| cursos     | PUT    | `/cursos/:id`       | Reemplazar curso                   |
| cursos     | PATCH  | `/cursos/:id`       | Actualizar parcialmente            |
| cursos     | DELETE | `/cursos/:id`       | Eliminar curso                     |

## Modelo de datos

### Profesores

```json
{
  "id": "string",
  "nombre": "string",
  "apellido": "string",
  "materias": [
    { "nombre": "string" }
  ]
}
```

### Alumnos

```json
{
  "id": "string",
  "nombre": "string",
  "apellido": "string",
  "promedio": 0
}
```

### Cursos

```json
{
  "id": "string",
  "nombre": "string",
  "duracion": 0,
  "dificultad": "string"
}
```

## Query params

- `_sort=nombre`
- `_page=1&_per_page=10`
- `_where=promedio==10`

## Solución de problemas

### POST falla con `Body must be a JSON object`

`json-server` valida que el body sea un objeto JSON válido. Causas frecuentes:

1. **Comas finales en JSON**  
   El JSON estricto no admite trailing commas dentro de objetos o arrays.

   ```json
   // ❌ No válido
   {
     "nombre": "Wakanda",
     "materias": [
       { "nombre": "Python" },
     ]
   }

   // ✅ Válido
   {
     "nombre": "Wakanda",
     "materias": [
       { "nombre": "Python" }
     ]
   }
   ```

2. **Falta la cabecera `Content-Type: application/json`**  
   Asegurate de enviar el header correcto.

   ```js
   fetch('http://localhost:3000/profesores', {
     method: 'POST',
     headers: { 'Content-Type': 'application/json' },
     body: JSON.stringify({
       nombre: 'Wakanda',
       apellido: '',
       materias: [
         { nombre: 'Python desde cero' },
         { nombre: 'C++ desde cero' },
         { nombre: 'ESP32 desde cero' }
       ]
     })
   });
   ```

   O con `curl`:

   ```bash
   curl -X POST http://localhost:3000/profesores \
     -H "Content-Type: application/json" \
     -d '{
       "nombre": "Wakanda",
       "apellido": "",
       "materias": [
         { "nombre": "Python desde cero" },
         { "nombre": "C++ desde cero" },
         { "nombre": "ESP32 desde cero" }
       ]
     }'
   ```

## Autor

- W4k4ndA
