# 📚 Portafolio — Documentación

Documentación técnica y de arquitectura del proyecto **portafolio**, un sistema full-stack compuesto por:

- 🐘 **portafolio-db** — Base de datos PostgreSQL dockerizada
- 🚀 **portafolio-api** — API REST en NestJS *(en construcción)*
- 🎨 **portafolio-frontend** — SPA en Angular *(en construcción)*

## 🗂️ Estructura del repositorio

```
portafolio-docs/
├── README.md                       # este archivo
├── docs/
│   ├── 01-database/                # documentación de la BD
│   │   ├── README.md
│   │   ├── setup.md                # guía paso a paso
│   │   ├── schema.md               # estructura de tablas
│   │   ├── docker-cheatsheet.md    # comandos útiles de Docker
│   │   └── troubleshooting.md      # errores comunes
│   ├── 02-api/                     # NestJS (próximamente)
│   ├── 03-frontend/                # Angular (próximamente)
│   └── 04-deployment/              # despliegue (futuro)
├── diagrams/                       # diagramas de arquitectura
└── assets/                         # imágenes y recursos
```

## 🏗️ Arquitectura general

```
┌──────────────────────────────────────────────┐
│                Tu máquina                    │
│                                              │
│  ┌──────────────────┐                        │
│  │  portafolio-db   │ ◄── localhost:5432     │
│  │  (PostgreSQL 16) │                        │
│  └────────┬─────────┘                        │
│           │                                  │
│  ┌────────┴───────────┐                      │
│  │  portafolio-api    │ ◄── localhost:3000   │
│  │  (NestJS)          │                      │
│  └────────┬───────────┘                      │
│           │                                  │
│  ┌────────┴─────────────┐                    │
│  │  portafolio-frontend │ ◄── localhost:4200 │
│  │  (Angular)           │                    │
│  └──────────────────────┘                    │
└──────────────────────────────────────────────┘
```

Cada servicio vive en **su propio repositorio** y se comunica con los demás vía HTTP/TCP en la red local.

## 🔗 Repositorios del proyecto

| Servicio | Repositorio | Estado |
|----------|-------------|--------|
| Base de datos | [portafolio-db](https://github.com/rodrigoandrescordova/portafolio-db) | ✅ Funcional |
| API | portafolio-api | 🚧 Pendiente |
| Frontend | portafolio-frontend | 🚧 Pendiente |

## 🚀 Quick start

¿Empezando desde cero? Sigue las guías en orden:

1. [Instalar y levantar la BD](./docs/01-database/setup.md)
2. *(próximamente)* Levantar la API
3. *(próximamente)* Levantar el Frontend

## 🛠️ Stack tecnológico

| Capa | Tecnología | Versión |
|------|-----------|---------|
| Base de datos | PostgreSQL | 16 (alpine) |
| Contenedores | Docker + Docker Compose | latest |
| Backend | NestJS | TBD |
| Frontend | Angular | TBD |
| ORM | Por decidir (TypeORM / Prisma) | — |

## 📝 Convenciones

- **Idioma del código:** inglés (nombres de variables, funciones, archivos)
- **Idioma de la documentación:** español
- **Idioma del dominio:** español (nombres de tablas, columnas, endpoints) — refleja el contexto chileno
- **Commits:** [Conventional Commits](https://www.conventionalcommits.org/) (`feat:`, `fix:`, `docs:`, etc.)

## 📖 Decisiones técnicas (ADRs)

Las decisiones importantes de arquitectura se registran en `docs/04-deployment/decisions/` *(por crear)*.

Algunas ya tomadas:
- **Polirepo en lugar de monorepo** — separación clara, mantenimiento independiente
- **PostgreSQL en lugar de MySQL/MariaDB** — mejor soporte para tipos avanzados, JSON, UUIDs
- **UUIDs en lugar de IDs autoincrementales** para entidades expuestas vía API — seguridad por oscuridad y mejor escalabilidad
- **RUT como string** — el dígito verificador puede ser `K`, no es un número

---

**Autor:** Rodrigo Córdova
**Última actualización:** 2026-04
