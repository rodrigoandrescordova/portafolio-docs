# 🐳 Docker — Cheatsheet

Comandos útiles para el día a día con Docker y Docker Compose.

## 🎯 Conceptos clave

| Concepto | Qué es |
|----------|--------|
| **Imagen** | Plantilla inmutable (ej: `postgres:16-alpine`) |
| **Contenedor** | Instancia corriendo de una imagen |
| **Volumen** | Almacenamiento persistente (sobrevive al borrado del contenedor) |
| **Red** | Permite que los contenedores se comuniquen entre sí |
| **Compose** | Herramienta para definir y orquestar múltiples contenedores via YAML |

## 📋 Comandos del día a día

> **Importante:** estos comandos deben ejecutarse desde el directorio donde está el `docker-compose.yml`.

### Ciclo de vida básico

```bash
# Levantar todos los servicios definidos en compose (en background)
docker compose up -d

# Apagar (los datos en volúmenes se conservan)
docker compose down

# Apagar Y BORRAR volúmenes (¡cuidado, borra datos!)
docker compose down -v

# Reiniciar
docker compose restart

# Reiniciar un servicio específico
docker compose restart postgres
```

### Inspección y monitoreo

```bash
# Ver servicios corriendo
docker compose ps

# Ver logs en tiempo real (todos los servicios)
docker compose logs -f

# Ver logs de un servicio específico
docker compose logs -f postgres

# Ver últimas N líneas
docker compose logs --tail=100 postgres

# Ver uso de recursos (CPU, RAM)
docker stats
```

### Acceder al contenedor

```bash
# Abrir shell dentro del contenedor de Postgres
docker compose exec postgres bash

# Conectarse a Postgres con psql (cliente CLI)
docker compose exec postgres psql -U portafolio_user -d portafolio
```

Una vez dentro de `psql`:

```sql
\dt                        -- listar tablas
\d usuarios                -- describir tabla usuarios
\l                         -- listar bases de datos
\q                         -- salir
SELECT * FROM usuarios;    -- consultar
```

### Backups y restore

```bash
# Backup completo de la BD a un archivo
docker compose exec postgres pg_dump -U portafolio_user portafolio > backup.sql

# Backup en formato custom (más compacto y flexible)
docker compose exec postgres pg_dump -U portafolio_user -Fc portafolio > backup.dump

# Restaurar desde un .sql
cat backup.sql | docker compose exec -T postgres psql -U portafolio_user -d portafolio

# Restaurar desde un .dump
docker compose exec -T postgres pg_restore -U portafolio_user -d portafolio < backup.dump
```

> 💡 Recuerda agregar `*.sql` y `*.dump` al `.gitignore` si guardas los backups en el repo.

## 🛠️ Comandos generales de Docker (sin compose)

```bash
# Listar contenedores corriendo
docker ps

# Listar TODOS los contenedores (incluso parados)
docker ps -a

# Listar imágenes descargadas
docker images

# Listar volúmenes
docker volume ls

# Ver detalles de un volumen específico
docker volume inspect portafolio_data

# Borrar un volumen específico (¡borra datos!)
docker volume rm portafolio_data

# Listar redes
docker network ls
```

## 🧹 Limpieza

```bash
# Borrar contenedores parados, redes sin uso, builds en caché
docker system prune

# Más agresivo: incluye imágenes sin uso
docker system prune -a

# Aún más agresivo: incluye volúmenes (¡cuidado!)
docker system prune -a --volumes
```

> ⚠️ Estos comandos liberan espacio pero pueden borrar cosas que querías conservar. Léelos antes de ejecutarlos. Te pedirán confirmación.

## 🔍 Troubleshooting rápido

### "El contenedor no levanta"

```bash
docker compose logs postgres
```

Lee el último error. Suelen ser:
- Puerto 5432 ocupado por otro Postgres local
- Permiso denegado en el volumen
- Sintaxis incorrecta en `init.sql`

### "Modifiqué `init.sql` pero no se aplican los cambios"

`init.sql` solo se ejecuta cuando el volumen se crea **por primera vez**. Para reaplicar:

```bash
docker compose down -v   # borra el volumen
docker compose up -d     # vuelve a crearlo todo desde init.sql
```

(Pierdes los datos actuales)

### "No puedo conectarme desde DBeaver/cliente externo"

Verifica:
1. `docker compose ps` muestra el contenedor `Up (healthy)`
2. La línea `ports:` en `docker-compose.yml` está descomentada (`5432:5432`)
3. No hay otro Postgres corriendo en `localhost:5432`. Verifica:
   - **Windows:** `netstat -ano | findstr :5432`
   - **Mac/Linux:** `lsof -i :5432`

### "Error: port is already allocated"

Otro proceso ya usa el puerto 5432. Opciones:
- Apaga el otro Postgres
- O cambia el puerto en `docker-compose.yml`: `"5433:5432"` (afuera 5433, adentro queda 5432)

## 📚 Recursos

- Documentación oficial Docker: https://docs.docker.com/
- Documentación Docker Compose: https://docs.docker.com/compose/
- Imagen oficial de Postgres: https://hub.docker.com/_/postgres
