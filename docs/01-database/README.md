# 🐘 Base de datos — `portafolio-db`

PostgreSQL 16 dockerizado con esquema enfocado al contexto chileno (RUT, regiones, comunas).

## 📚 Documentos en esta sección

| Documento | Descripción |
|-----------|-------------|
| [setup.md](./setup.md) | Guía paso a paso para levantar la BD desde cero |
| [schema.md](./schema.md) | Diseño de tablas, relaciones y decisiones |
| [docker-cheatsheet.md](./docker-cheatsheet.md) | Comandos útiles de Docker en el día a día |
| [troubleshooting.md](./troubleshooting.md) | Errores comunes y soluciones |

## 🔗 Repositorio

[github.com/rodrigoandrescordova/portafolio-db](https://github.com/rodrigoandrescordova/portafolio-db)

## ⚡ Resumen rápido

```bash
# clonar
git clone https://github.com/rodrigoandrescordova/portafolio-db.git
cd portafolio-db

# levantar
docker compose up -d

# verificar
docker compose ps
```

**Datos de conexión:**
- Host: `localhost`
- Puerto: `5432`
- Base de datos: `portafolio`
- Usuario: `portafolio_user`
- Contraseña: `portafolio_pass_2026`

## 🗄️ Tablas

- `regiones` — catálogo de las 16 regiones de Chile
- `comunas` — catálogo de comunas (FK a `regiones`)
- `usuarios` — datos de usuarios (RUT, nombres, apellidos, email, teléfono, comuna, región)
