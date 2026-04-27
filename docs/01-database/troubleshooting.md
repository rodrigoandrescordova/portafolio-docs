# 🆘 Troubleshooting

Errores comunes al trabajar con `portafolio-db` y sus soluciones.

## 🐳 Problemas con Docker

### `docker: command not found`

Docker Desktop no está instalado o no está en el PATH.

**Solución:**
1. Instala Docker Desktop: https://www.docker.com/products/docker-desktop/
2. En Windows, reinicia el PC tras la instalación
3. Verifica que la app esté corriendo (ícono de ballena en la barra de tareas)

### `Cannot connect to the Docker daemon`

Docker Desktop no está abierto.

**Solución:** abre Docker Desktop y espera a que diga "Engine running" (esquina inferior izquierda).

### `port is already allocated` o `bind: address already in use`

El puerto 5432 ya lo está usando otro proceso (probablemente otro Postgres).

**Diagnóstico:**

```bash
# Windows (PowerShell)
netstat -ano | findstr :5432

# Mac/Linux
lsof -i :5432
```

**Soluciones:**

1. **Apagar el otro Postgres** (si tienes uno instalado nativo y no lo necesitas)
2. **Cambiar el puerto del contenedor.** Editar `docker-compose.yml`:
   ```yaml
   ports:
     - "5433:5432"   # afuera 5433, adentro 5432 igual
   ```
   Luego conectarse con DBeaver al puerto **5433** en vez de **5432**.

### `permission denied while trying to connect to the Docker daemon socket`

(Linux) Tu usuario no está en el grupo `docker`.

**Solución:**

```bash
sudo usermod -aG docker $USER
# cierra sesión y vuelve a entrar
```

## 🐘 Problemas con PostgreSQL

### El contenedor levanta pero queda en estado `unhealthy`

Probablemente un error en `init.sql`.

**Diagnóstico:**

```bash
docker compose logs postgres
```

Busca líneas con `ERROR:` o `FATAL:`. Te indicarán la línea exacta del SQL que falló.

**Solución:**
1. Corregir el error en `sql/init.sql`
2. Borrar el volumen y recrear:
   ```bash
   docker compose down -v
   docker compose up -d
   ```

### Modifiqué `init.sql` pero los cambios no se aplican

**Razón:** `init.sql` solo se ejecuta la primera vez que se crea el volumen. Si el volumen ya existe (con o sin datos), Docker lo ignora.

**Soluciones:**

**Opción A — Reset completo (pierde datos):**

```bash
docker compose down -v
docker compose up -d
```

**Opción B — Aplicar SQL manualmente (conserva datos):**

Conéctate con DBeaver y ejecuta el SQL nuevo a mano. O desde la terminal:

```bash
docker compose exec -T postgres psql -U portafolio_user -d portafolio < sql/cambios.sql
```

### `password authentication failed for user "portafolio_user"`

Las credenciales no coinciden.

**Verifica que estés usando exactamente:**
- Usuario: `portafolio_user`
- Contraseña: `portafolio_pass_2026`
- Base de datos: `portafolio`

**Si modificaste las variables en `docker-compose.yml`** después de la primera vez, **no se actualizan** porque el usuario ya existe en el volumen.

**Solución:** `docker compose down -v && docker compose up -d` (o cambiar la contraseña vía `psql`).

### `database "portafolio" does not exist`

El volumen no se creó correctamente o no se ejecutó el `init.sql`.

**Solución:**

```bash
docker compose down -v
docker compose up -d
docker compose logs postgres   # ver que se ejecutó init.sql
```

## 🔌 Problemas de conexión externa (DBeaver, NestJS, etc.)

### "Connection refused" desde DBeaver

**Checklist:**

1. ¿El contenedor está `Up (healthy)`?
   ```bash
   docker compose ps
   ```
2. ¿Estás conectándote a `localhost`? (No a `127.0.0.1` en algunos casos de Docker en Windows)
3. ¿El puerto coincide? Por defecto **5432**.
4. ¿Tu antivirus/firewall está bloqueando el puerto?

### DBeaver pide instalar driver y falla

Es un problema de red de DBeaver. Solución:

1. **Database → Driver Manager**
2. Buscar **PostgreSQL** → **Edit**
3. Pestaña **Libraries** → **Download/Update**
4. Si igual falla, descargar el JAR manualmente: https://jdbc.postgresql.org/download/

### `FATAL: too many connections`

Tienes muchas conexiones abiertas (DBeaver, NestJS, scripts) y se llenó el pool.

**Solución temporal:**

```bash
docker compose restart postgres
```

**Solución definitiva:** cerrar conexiones que no usas o aumentar `max_connections` en la config de Postgres.

## 📜 Problemas con Git / GitHub

### `Permission denied (publickey)` o `Authentication failed`

Si usas HTTPS:
- Verifica que estés usando un **Personal Access Token (PAT)** como password (no tu contraseña real)
- Genera el token en https://github.com/settings/tokens con scope `repo`

Si usas SSH:
- Verifica que tu llave pública esté agregada en GitHub
- Prueba: `ssh -T git@github.com`

### `failed to push some refs`

El repo remoto tiene commits que no tienes localmente.

**Solución:**

```bash
git pull origin main --allow-unrelated-histories
git push -u origin main
```

### `src refspec main does not match any`

Tu rama local se llama distinto a `main` (probablemente `master`).

**Solución:**

```bash
git branch -M main
git push -u origin main
```

## 🆘 Reset total (cuando todo falla)

Si nada funciona y quieres empezar de cero:

```bash
# 1. Apagar y borrar todo
docker compose down -v

# 2. (Opcional) Limpiar imágenes y caché
docker system prune -a

# 3. Verificar que no quede nada
docker ps -a
docker volume ls

# 4. Volver a levantar
docker compose up -d
```

## 📞 Si nada de esto resuelve tu problema

1. **Captura los logs:** `docker compose logs --no-color postgres > log.txt`
2. **Anota:** sistema operativo, versión de Docker, comando que ejecutaste, error exacto
3. **Busca en:**
   - Stack Overflow (con la etiqueta `docker` y `postgresql`)
   - GitHub Issues de la imagen oficial: https://github.com/docker-library/postgres/issues
