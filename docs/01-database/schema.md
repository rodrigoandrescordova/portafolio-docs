# 🗄️ Esquema de la base de datos

## 📊 Diagrama de relaciones

```
┌─────────────────┐
│    regiones     │
├─────────────────┤
│ id    (PK)      │◄─────┐
│ codigo (UNIQUE) │      │
│ nombre          │      │
└─────────────────┘      │
                         │
        ┌────────────────┘
        │
┌───────┴─────────┐
│     comunas     │
├─────────────────┤
│ id     (PK)     │◄────┐
│ nombre          │     │
│ region_id (FK)  │     │
└─────────────────┘     │
                        │
        ┌───────────────┘
        │
┌───────┴───────────────────┐
│        usuarios           │
├───────────────────────────┤
│ id     (PK, UUID)         │
│ rut    (UNIQUE)           │
│ nombres                   │
│ apellido_paterno          │
│ apellido_materno          │
│ email  (UNIQUE)           │
│ telefono                  │
│ comuna_id (FK)            │
│ region_id (FK)            │
│ activo                    │
│ created_at                │
│ updated_at                │
└───────────────────────────┘
```

## 📋 Tablas

### `regiones`

Catálogo de las 16 regiones de Chile.

| Columna | Tipo | Restricción | Descripción |
|---------|------|-------------|-------------|
| `id` | `SERIAL` | PK | ID autoincremental |
| `codigo` | `VARCHAR(5)` | UNIQUE, NOT NULL | Código romano (`RM`, `V`, `VIII`, etc.) |
| `nombre` | `VARCHAR(100)` | NOT NULL | Nombre oficial |

**Datos precargados:** las 16 regiones oficiales (XV, I, II, III, IV, V, RM, VI, VII, XVI, VIII, IX, XIV, X, XI, XII).

### `comunas`

Catálogo de comunas, ligadas a una región.

| Columna | Tipo | Restricción | Descripción |
|---------|------|-------------|-------------|
| `id` | `SERIAL` | PK | ID autoincremental |
| `nombre` | `VARCHAR(100)` | NOT NULL | Nombre de la comuna |
| `region_id` | `INT` | FK → `regiones.id`, NOT NULL, ON DELETE RESTRICT | Región a la que pertenece |

**Datos precargados:** 7 comunas de la Región Metropolitana como muestra. *(Pendiente: cargar las 346 comunas oficiales de Chile.)*

### `usuarios`

Tabla principal con datos de personas.

| Columna | Tipo | Restricción | Descripción |
|---------|------|-------------|-------------|
| `id` | `UUID` | PK, default `uuid_generate_v4()` | Identificador único |
| `rut` | `VARCHAR(12)` | UNIQUE, NOT NULL | RUT chileno (formato `12345678-9`) |
| `nombres` | `VARCHAR(100)` | NOT NULL | Nombres |
| `apellido_paterno` | `VARCHAR(100)` | NOT NULL | Apellido paterno |
| `apellido_materno` | `VARCHAR(100)` | NULLABLE | Apellido materno (opcional) |
| `email` | `VARCHAR(150)` | UNIQUE, NOT NULL | Correo electrónico |
| `telefono` | `VARCHAR(20)` | NULLABLE | Formato libre (ej: `+56912345678`) |
| `comuna_id` | `INT` | FK → `comunas.id`, ON DELETE SET NULL | Comuna |
| `region_id` | `INT` | FK → `regiones.id`, ON DELETE SET NULL | Región |
| `activo` | `BOOLEAN` | default TRUE | Soft delete |
| `created_at` | `TIMESTAMP` | default CURRENT_TIMESTAMP | Fecha de creación |
| `updated_at` | `TIMESTAMP` | default CURRENT_TIMESTAMP | Fecha de última modificación (auto) |

**Índices:**
- `idx_usuarios_email` — búsquedas por email
- `idx_usuarios_rut` — búsquedas por RUT

**Trigger:**
- `trigger_usuarios_updated_at` — actualiza `updated_at` automáticamente en cada UPDATE.

## 🤔 Decisiones de diseño

### ¿Por qué UUID en `usuarios.id` y no SERIAL?

**Ventajas del UUID:**
- No revela cuántos usuarios hay (`/usuarios/1234` muestra que hay al menos 1233 antes)
- No permite enumerar la API (un atacante no puede iterar `/usuarios/1`, `/usuarios/2`, ...)
- Si en el futuro fusionas BDs (sharding, microservicios), no hay colisiones
- Se pueden generar en el cliente antes de insertar

**Trade-off:** los UUIDs son más grandes (16 bytes vs 4) y los índices son ligeramente menos eficientes que con enteros. Para una tabla expuesta vía API pública, vale la pena.

Para `regiones` y `comunas` se usa `SERIAL` porque son catálogos cerrados, no se exponen como recursos REST principales y rara vez se consultan por ID directamente.

### ¿Por qué `rut` es VARCHAR y no INT?

El dígito verificador del RUT puede ser `K`, lo que descarta cualquier tipo numérico. Además, almacenarlo como string permite preservar el formato (`12.345.678-9` vs `12345678-9`).

**Convención adoptada:** se guarda sin puntos, con guion: `12345678-9`.

Para validar el RUT en la API se usará el algoritmo del módulo 11 (lógica chilena estándar).

### ¿Por qué apellido paterno y materno separados?

Estándar en Chile y en general en países de habla hispana. El modelo gringo `first_name` / `last_name` no aplica bien al contexto local.

### ¿Por qué `region_id` en `usuarios` si ya está en `comunas`?

Es **redundancia controlada** por dos razones:

1. **Performance:** evita un JOIN cuando solo necesitas la región del usuario
2. **Flexibilidad futura:** permite tener usuarios con región pero sin comuna específica (ej: regiones extremas con poca data, o usuarios extranjeros)

**Riesgo:** que `region_id` no coincida con `comunas.region_id`. Esto se valida en la capa de aplicación (NestJS) al insertar/actualizar.

### ¿Soft delete (`activo`) en lugar de DELETE?

Permite "desactivar" usuarios sin perder histórico. Cuando se borra un usuario:
- Sus FKs en otras tablas no quedan rotas
- El histórico de auditoría se preserva
- Es reversible

El borrado físico solo ocurriría por requerimiento legal (ej: ley de protección de datos).

### `ON DELETE` strategies

| Relación | Estrategia | Razón |
|----------|------------|-------|
| `comunas.region_id` → `regiones` | `RESTRICT` | No permitir borrar una región si hay comunas |
| `usuarios.comuna_id` → `comunas` | `SET NULL` | Si se borra la comuna, el usuario queda sin comuna pero no se pierde |
| `usuarios.region_id` → `regiones` | `SET NULL` | Igual que el anterior |

## 🔮 Pendientes y mejoras futuras

- [ ] Cargar las 346 comunas oficiales de Chile (no solo las 7 de muestra)
- [ ] Agregar `genero` (catálogo separado o ENUM)
- [ ] Agregar `fecha_nacimiento` (DATE)
- [ ] Agregar tabla `direcciones` (1:N con `usuarios`) para soportar múltiples domicilios
- [ ] Agregar tabla `auth` (separar autenticación de datos personales)
- [ ] Agregar tabla `roles` y `usuarios_roles` (para autorización)
- [ ] Considerar particionamiento si la tabla `usuarios` crece mucho
