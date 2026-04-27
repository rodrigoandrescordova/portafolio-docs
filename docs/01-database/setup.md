# 🚀 Setup de la base de datos

Guía completa para levantar `portafolio-db` desde cero en un equipo nuevo.

## ✅ Requisitos previos

- **Docker Desktop** instalado y corriendo
  - Descarga: https://www.docker.com/products/docker-desktop/
  - En Windows requiere WSL2 activado (el instalador lo gestiona)
- **Git** instalado
- **DBeaver** *(opcional pero recomendado)* — cliente visual de BD
  - Descarga: https://dbeaver.io/download/

Verificación:

```bash
docker --version
docker compose version
git --version
```

## 📁 Estructura del repo `portafolio-db`

```
portafolio-db/
├── docker-compose.yml    # orquestador del contenedor
├── sql/
│   └── init.sql          # script de creación de tablas y datos iniciales
├── .gitignore
└── README.md
```

## 🐳 Conceptos básicos de Docker (mínimo viable)

Antes de seguir, tres conceptos clave:

| Concepto | Analogía culinaria | Qué es realmente |
|----------|-------------------|------------------|
| **Imagen** | La receta | Plantilla con todo lo necesario para correr una app (PostgreSQL en este caso) |
| **Contenedor** | El plato cocinado | Una instancia corriendo de una imagen |
| **Volumen** | La despensa | Almacenamiento persistente que sobrevive aunque el contenedor se borre |

Sin volumen, cada vez que apagues el contenedor pierdes todos los datos. **El volumen es lo que hace que tu BD sea persistente.**

## 📄 El archivo `docker-compose.yml`

```yaml
services:
  postgres:
    image: postgres:16-alpine
    container_name: portafolio_db
    restart: unless-stopped
    environment:
      POSTGRES_DB: portafolio
      POSTGRES_USER: portafolio_user
      POSTGRES_PASSWORD: portafolio_pass_2026
    ports:
      - "5432:5432"
    volumes:
      - portafolio_data:/var/lib/postgresql/data
      - ./sql/init.sql:/docker-entrypoint-initdb.d/init.sql
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U portafolio_user -d portafolio"]
      interval: 10s
      timeout: 5s
      retries: 5

volumes:
  portafolio_data:
    name: portafolio_data
```

### Explicación línea por línea

| Línea | Qué hace |
|-------|----------|
| `image: postgres:16-alpine` | Descarga la imagen oficial de PostgreSQL 16 (versión "alpine" = liviana, ~80 MB) |
| `container_name` | Nombre amigable visible en Docker Desktop |
| `restart: unless-stopped` | Si el contenedor cae, Docker lo reinicia automáticamente |
| `environment` | Crea la BD `portafolio`, usuario y contraseña al iniciar |
| `ports: 5432:5432` | Expone Postgres en `localhost:5432` |
| `volumes` (línea 1) | "Despensa" persistente para los datos |
| `volumes` (línea 2) | Inyecta `init.sql` para que Postgres lo ejecute al crearse |
| `healthcheck` | Docker verifica que Postgres realmente esté listo (no solo "encendido") |

## 📜 El script `init.sql`

Crea las tablas y carga datos iniciales. Se ejecuta **solo la primera vez** que se crea el volumen.

Ver el archivo completo en el repo: [`sql/init.sql`](https://github.com/rodrigoandrescordova/portafolio-db/blob/main/sql/init.sql)

Contenido resumido:
- Extensión `uuid-ossp` (para generar UUIDs automáticamente)
- Tabla `regiones` (16 regiones de Chile precargadas)
- Tabla `comunas` (con FK a `regiones`)
- Tabla `usuarios` (RUT, nombres, apellidos, email, teléfono, comuna, región)
- Trigger automático para `updated_at`
- Usuario de prueba: `Juan Pérez González`

> 📖 Ver detalles del esquema en [schema.md](./schema.md)

## ▶️ Levantar la BD

Desde la raíz del repo `portafolio-db`:

```bash
docker compose up -d
```

El flag `-d` (detached) corre en segundo plano.

**Primera ejecución:** descarga la imagen (~80 MB), crea el volumen, ejecuta `init.sql`. Tarda 1-2 minutos.

**Ejecuciones posteriores:** levanta el contenedor en segundos.

### Verificar que está corriendo

```bash
docker compose ps
```

Salida esperada:

```
NAME            IMAGE                STATUS                   PORTS
portafolio_db   postgres:16-alpine   Up X seconds (healthy)   0.0.0.0:5432->5432/tcp
```

Lo importante: status **`Up`** y **`(healthy)`**. Si dice `(starting)`, espera 10-15 segundos.

### Ver logs

```bash
docker compose logs -f
```

(Salir del log con `Ctrl+C` — esto NO apaga la BD)

## 🔌 Conectarse con DBeaver

1. Abrir DBeaver → **Database → New Database Connection**
2. Elegir **PostgreSQL** → Next
3. Datos:
   - Host: `localhost`
   - Port: `5432`
   - Database: `portafolio`
   - Username: `portafolio_user`
   - Password: `portafolio_pass_2026`
4. Marcar **Save password**
5. La primera vez ofrecerá descargar el driver de PostgreSQL → aceptar
6. **Test Connection** → debe decir "Connected"
7. **Finish**

### Explorar la BD

En el panel izquierdo:

```
portafolio
└── Databases
    └── portafolio
        └── Schemas
            └── public
                └── Tables
                    ├── comunas
                    ├── regiones
                    └── usuarios
```

**Ver datos de una tabla:** doble click en la tabla → pestaña **Data**.

**Ejecutar SQL:** click derecho en la BD → **SQL Editor → New SQL Editor**.

Ejemplo de query útil:

```sql
SELECT
    u.rut,
    u.nombres,
    u.apellido_paterno,
    c.nombre AS comuna,
    r.nombre AS region
FROM usuarios u
LEFT JOIN comunas c ON c.id = u.comuna_id
LEFT JOIN regiones r ON r.id = u.region_id;
```

Ejecutar con **Ctrl+Enter** (Windows/Linux) o **Cmd+Enter** (Mac).

## ⚠️ Notas importantes

### `init.sql` solo se ejecuta una vez

`init.sql` se ejecuta cuando el volumen se crea **por primera vez**. Si modificas el archivo y haces `docker compose restart`, los cambios **NO se aplican**.

Para aplicar cambios al esquema hay dos caminos:

**Opción 1 — Borrar todo y recrear (pierde datos):**

```bash
docker compose down -v
docker compose up -d
```

**Opción 2 — Aplicar cambios manualmente vía DBeaver (conserva datos):**

Conectarte y ejecutar el SQL nuevo a mano.

> 💡 Cuando exista la API con NestJS, se usarán **migraciones** (TypeORM/Prisma) para gestionar cambios al esquema sin perder datos. Es el approach profesional.

### Las contraseñas en el repo

Las credenciales que aparecen en `docker-compose.yml` son **solo para desarrollo local**. En producción se manejan con variables de entorno o secret managers (nunca commiteadas).

## 🆘 Si algo falla

Ver [troubleshooting.md](./troubleshooting.md).
