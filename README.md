# 🚀 FastAPI CRUD — Dos Implementaciones

API REST completa con operaciones CRUD implementada en **dos versiones**, ideal para entender
la evolución de una API desde un prototipo hasta producción.

| Versión | Almacenamiento | Ideal para |
|---|---|---|
| `json_version/` | Archivo JSON | Aprender, prototipos rápidos |
| `sqlmodel_version/` | SQLite → PostgreSQL | Proyectos reales, producción |

---

## 🛠 Tecnologías

- **[FastAPI](https://fastapi.tiangolo.com/)** — Framework web moderno y rápido
- **[Pydantic v2](https://docs.pydantic.dev/)** — Validación de datos con tipado Python
- **[SQLModel](https://sqlmodel.tiangolo.com/)** — ORM que combina Pydantic + SQLAlchemy
- **SQLite** — Base de datos local para desarrollo (sin configuración extra)
- **PostgreSQL** — Base de datos para producción (solo cambia la URL)

---

## 📁 Estructura del proyecto

```
fastapi-crud-portfolio/
│
├── json_version/           # Versión sin base de datos
│   ├── main.py             # Endpoints FastAPI
│   ├── models.py           # Esquemas Pydantic
│   ├── database.py         # Lectura/escritura del archivo JSON
│   └── datos.json          # Generado automáticamente al crear el primer item
│
├── sqlmodel_version/       # Versión con base de datos real
│   ├── main.py             # Endpoints FastAPI
│   ├── models.py           # Modelos SQLModel (tabla + esquemas)
│   ├── database.py         # Engine, sesiones y creación de tablas
│   └── database.db         # Generado automáticamente por SQLite
│
├── requirements.txt        # Dependencias del proyecto
├── .env.example            # Plantilla de variables de entorno
├── .gitignore              # Archivos ignorados por Git
└── README.md               # Este archivo
```

---

## ⚡ Instalación y ejecución

### 1. Clona el repositorio

```bash
git clone https://github.com/tu-usuario/fastapi-crud-portfolio.git
cd fastapi-crud-portfolio
```

### 2. Crea un entorno virtual e instala dependencias

```bash
python -m venv .venv
source .venv/bin/activate        # Linux / macOS
# .venv\Scripts\activate         # Windows

pip install -r requirements.txt
```

### 3. Ejecuta la versión que quieras

**Versión JSON (sin base de datos):**
```bash
cd json_version
fastapi dev main.py
```

**Versión SQLModel (con base de datos):**
```bash
cd sqlmodel_version
fastapi dev main.py
```

Abre la documentación interactiva en tu navegador:
- **Swagger UI:** http://localhost:8000/docs
- **ReDoc:** http://localhost:8000/redoc

---

## 📡 Endpoints

Ambas versiones exponen exactamente los mismos endpoints:

| Método | Ruta | Descripción | Código |
|--------|------|-------------|--------|
| `POST` | `/items` | Crea un nuevo item | `201` |
| `GET` | `/items` | Lista todos los items | `200` |
| `GET` | `/items/{id}` | Obtiene un item por ID | `200` |
| `PUT` | `/items/{id}` | Actualiza un item | `200` |
| `DELETE` | `/items/{id}` | Elimina un item | `204` |

### Ejemplos con `curl`

**Crear un item:**
```bash
curl -X POST http://localhost:8000/items \
  -H "Content-Type: application/json" \
  -d '{"nombre": "Laptop", "descripcion": "Para desarrollo", "precio": 999.99}'
```

**Listar todos:**
```bash
curl http://localhost:8000/items
```

**Obtener por ID:**
```bash
curl http://localhost:8000/items/1
```

**Actualizar:**
```bash
curl -X PUT http://localhost:8000/items/1 \
  -H "Content-Type: application/json" \
  -d '{"nombre": "Laptop Pro", "descripcion": "Actualizada", "precio": 1299.99}'
```

**Eliminar:**
```bash
curl -X DELETE http://localhost:8000/items/1
```

### Esquema del body (POST / PUT)

```json
{
  "nombre": "string (requerido, 1-100 chars)",
  "descripcion": "string (opcional, default: '')",
  "precio": "float (requerido, > 0)"
}
```

---

## 🗄 Usar PostgreSQL en producción

La versión SQLModel está preparada para escalar. Solo necesitas:

1. Instalar el driver de PostgreSQL:
   ```bash
   pip install psycopg2-binary
   ```

2. Crear el archivo `.env` (copia `.env.example`):
   ```bash
   cp .env.example .env
   ```

3. Editar `.env` con tu URL de conexión:
   ```
   DATABASE_URL=postgresql+psycopg2://usuario:contraseña@localhost:5432/mi_db
   ```

El modelo, los endpoints y la lógica de sesiones **no cambian nada**.

---

## 🤔 ¿Cuándo usar JSON vs base de datos?

| Criterio | JSON | SQLModel + DB |
|----------|------|--------------|
| Configuración | ✅ Ninguna | ⚙️ Mínima |
| Consultas complejas | ❌ Loops Python | ✅ SQL (WHERE, JOIN, ORDER) |
| Múltiples usuarios simultáneos | ❌ Race conditions | ✅ Transacciones ACID |
| Escalabilidad | ❌ Lento con muchos datos | ✅ Indexado, optimizado |
| Depuración | ✅ Abre el .json y ves todo | ⚙️ Necesitas cliente SQL |
| Aprendizaje | ✅ Ideal para empezar | ✅ Necesario para producción |

**Regla de oro:** Empieza con JSON si estás aprendiendo o prototipando. Migra a base de datos en cuanto necesites múltiples usuarios, consultas complejas o datos que importan de verdad.

---

## 🔮 Sugerencias de mejora

Si quieres ir más lejos, aquí hay ideas ordenadas por dificultad:

**Nivel básico:**
- [ ] Agregar paginación a `GET /items` (`?skip=0&limit=10`)
- [ ] Agregar filtros por precio o nombre (`?nombre=laptop`)
- [ ] Validaciones extra en los modelos (regex, rangos)

**Nivel intermedio:**
- [ ] **Autenticación JWT** con `python-jose` y `passlib`
- [ ] **Tests automáticos** con `pytest` y `httpx`
- [ ] **Migraciones de base de datos** con Alembic
- [ ] Separar endpoints en routers (`APIRouter`)

**Nivel avanzado:**
- [ ] **Docker + Docker Compose** (app + PostgreSQL)
- [ ] **CI/CD** con GitHub Actions (tests automáticos en cada push)
- [ ] **Despliegue** en Railway, Render o AWS
- [ ] **Rate limiting** y caché con Redis

---

## 📄 Licencia

MIT — libre para usar, modificar y distribuir.
