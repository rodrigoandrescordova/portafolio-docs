# 🚀 API — `portafolio-api` *(en construcción)*

API REST construida con **NestJS** que consume la base de datos y expone endpoints para el frontend.

## 📚 Documentos planificados

- [ ] `setup.md` — Cómo crear y levantar el proyecto NestJS
- [ ] `architecture.md` — Estructura de carpetas, módulos, capas
- [ ] `endpoints.md` — Documentación de endpoints REST
- [ ] `database-connection.md` — Conexión a Postgres con TypeORM/Prisma
- [ ] `validation.md` — DTOs, validación con `class-validator`, validador de RUT
- [ ] `auth.md` — Autenticación y autorización (cuando aplique)
- [ ] `dockerization.md` — Dockerizar la API
- [ ] `testing.md` — Tests unitarios e integración

## 🔗 Repositorio

*(Pendiente de crear)*

## 🎯 Stack planificado

- NestJS (última versión estable)
- TypeScript
- TypeORM o Prisma *(por decidir)*
- class-validator + class-transformer
- Swagger/OpenAPI para documentar endpoints
- Jest para tests

## 📡 Endpoints planificados

```
GET    /usuarios              — listar usuarios
GET    /usuarios/:id          — obtener un usuario
POST   /usuarios              — crear usuario
PATCH  /usuarios/:id          — actualizar usuario
DELETE /usuarios/:id          — soft delete (activo = false)

GET    /regiones              — listar regiones
GET    /regiones/:id/comunas  — comunas de una región
GET    /comunas               — listar comunas
```
