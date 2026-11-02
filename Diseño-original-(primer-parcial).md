> 📄 Parte de la documentación del proyecto (versión 2.1). [← Volver al inicio](Home)

# Diseño original del primer parcial

Esta página resume **cómo se diseñó el sistema al inicio** (entrega del 24/08/2026): arquitectura, bases de datos, prototipos y plan de trabajo. Se conserva como referencia histórica.

> ⚠️ **Importante:** varias cosas cambiaron al construirlo. Cuando el diseño y lo implementado no coinciden, manda lo implementado. Ver Home → *Correcciones respecto al primer parcial* y [Microservicios del segundo parcial](Microservicios-del-segundo-parcial).

---

## Arquitectura planeada

El plan original era desplegar en **Google Cloud** con **7 microservicios** detrás de **Nginx**, usando tres bases de datos: **PostgreSQL** (datos principales), **MongoDB** (resultados de simulación) y **Redis** (sesiones, caché y cola), más **Cloud Storage** para fotos.

```mermaid
flowchart LR
    C["<b>Clientes</b><br/>Web · Android · Escritorio"] --> N["<b>Nginx</b><br/>puerta de entrada"]
    N --> M["<b>7 microservicios</b><br/>auth · catálogos · vigilancia<br/>escenarios · simulación<br/>analítica · monitoreo"]
    M --> PG[("PostgreSQL")]
    M --> MG[("MongoDB")]
    M --> RD[("Redis")]
    M --> GCS[("Cloud Storage")]
    M --> W["Motor de simulación<br/>Python · C++/CUDA"]
```

- Diagrama editable original: archivo Draw.io «Arquitectura GCP v2 sin Docker».
- Lo que realmente se construyó: **26 microservicios locales con Docker**, sin GCP, Nginx, MongoDB ni Cloud Storage en el segundo parcial.

---

## Modelo de PostgreSQL (migraciones 001 a 010)

PostgreSQL guarda la información **permanente y relacionada** del sistema. Las migraciones son archivos SQL numerados (sin Alembic); la tabla `schema_migrations` registra cuáles ya se aplicaron.

| Migración | Contenido |
|---|---|
| 001 | Extensiones, funciones compartidas (actualizar `updated_at`; bitácora de **solo inserción**) y control de migraciones |
| 002 | Seguridad: `users`, `roles`, `permissions`, `user_roles`, `role_permissions`, `password_resets`, `devices` |
| 003 | Sistema: `audit_log` (inmutable), `notifications`, `system_settings` |
| 004 | Catálogos: `diseases`, `regions` (estado → municipio → AGEB), `intervention_types` |
| 005 | Vigilancia: `vaccine_lots`, `cases`, `case_attachments` |
| 006 | Escenarios: `scenarios`, `scenario_versions`, `scenario_interventions` |
| 007 | Simulación: `simulation_batches`, `simulation_runs` |
| 008 | Comentarios de tablas y columnas |
| 009 | Un rol de base de datos por microservicio (`app_auth`, `app_catalog`, `app_scenario`, `app_simulation`, `app_surveillance`, `app_analytics`, `app_monitoring`, `app_web`): todos leen; cada uno escribe solo lo suyo; todos insertan en la bitácora |
| 010 | Carga inicial: 4 roles, permisos, enfermedades, regiones, tipos de intervención y configuración |

### Diagrama entidad‑relación (simplificado)

```mermaid
erDiagram
    users ||--o{ user_roles : tiene
    roles ||--o{ user_roles : asignado
    roles ||--o{ role_permissions : incluye
    permissions ||--o{ role_permissions : otorga
    users ||--o{ devices : usa
    users ||--o{ audit_log : genera
    users ||--o{ notifications : recibe
    regions ||--o{ regions : contiene
    diseases ||--o{ cases : diagnostica
    regions ||--o{ cases : ubica
    vaccine_lots ||--o{ cases : aplica
    cases ||--o{ case_attachments : evidencia
    diseases ||--o{ scenarios : modela
    regions ||--o{ scenarios : abarca
    scenarios ||--o{ scenario_versions : versiona
    scenario_versions ||--o{ scenario_interventions : programa
    intervention_types ||--o{ scenario_interventions : tipo
    scenario_versions ||--o{ simulation_batches : lanza
    simulation_batches ||--o{ simulation_runs : agrupa
```

Diagrama completo en dbdiagram: https://dbdiagram.io/d/IntegracionDB-6a8fa66d698f76ad5cc86922

### Qué guarda cada tabla

| Tabla | Para qué sirve | Campos principales |
|---|---|---|
| `users` | Cuentas | usuario, correo, contraseña cifrada, nombre, activo, intentos fallidos, último acceso |
| `roles` / `permissions` | Roles y permisos (`recurso.acción`: read, create, update, delete, publish, run, export, approve) | código, nombre |
| `user_roles` / `role_permissions` | Quién tiene qué rol / qué permite cada rol (la matriz de permisos) | — |
| `password_resets` | Solicitudes de cambio de contraseña | token (cifrado), vence, usado |
| `devices` | Celulares registrados | identificador, plataforma, modelo, revocado |
| `audit_log` | Bitácora: quién hizo qué, cuándo y desde dónde. **No se puede editar ni borrar** | acción, entidad, correlation_id, IP, antes/después |
| `notifications` | Avisos al usuario | tipo, título, leído |
| `system_settings` | Configuración global | clave, valor |
| `diseases` | Enfermedades y sus parámetros | código, nombre, parámetros |
| `regions` | Estado, municipios y AGEB (claves INEGI) | nivel, región padre, población, centroide |
| `intervention_types` | Tipos de medida | capa a la que afecta, esquema de parámetros |
| `vaccine_lots` | Lotes de vacuna | código, fabricante, dosis totales/usadas, caducidad |
| `cases` | Casos de campo | folio local, enfermedad, municipio, edad, sexo, fechas, coordenadas, resultado, gravedad, estado |
| `case_attachments` | Fotos de un caso | ruta, tipo, tamaño, SHA‑256, privacidad |
| `scenarios` / `scenario_versions` | Escenarios y sus versiones | nombre, enfermedad, región, dueño, estado / número de versión, población, días |
| `scenario_interventions` | Medidas de cada versión | tipo, días inicio‑fin, cobertura, cumplimiento, parámetros, orden |
| `simulation_batches` / `simulation_runs` | Lotes y corridas | motor, estado, semilla, réplica, progreso, versión del motor |

**Datos de arranque (010):** enfermedades *SARS‑CoV‑2 (linaje ancestral)*, *Influenza estacional A(H1N1)* y *Patógeno hipotético X*; Nuevo León (5,784,442 hab.) y municipios como Monterrey, San Pedro, Guadalupe, Apodaca, Escobedo, Santa Catarina, San Nicolás, Juárez, García y Santiago; intervenciones *Cierre de escuelas, Reducción de aforo, Cubrebocas, Cierre de centros de trabajo, Vacunación, Testeo y aislamiento*.

---

## Diseño de MongoDB (no implementado aún)

MongoDB iba a guardar los **resultados voluminosos** de las simulaciones, en la base `epidemiology_simulations` con 4 colecciones:

| Colección | Qué guarda |
|---|---|
| `simulation_daily_series` | La serie diaria de cada réplica, en «páginas» de días: susceptibles, expuestos, infectados activos, recuperados, hospitalizados, UCI y muertes acumuladas, con desglose por edad (0‑17, 18‑29, 30‑59, 60+) y por AGEB |
| `ensemble_aggregates` | El resumen del conjunto de réplicas: medianas (día y tamaño del pico, tasa de ataque, muertes), días‑persona perdidos, días‑cama, datos para Pareto (costo, muertes, si es no dominado) y percentiles diarios 25/50/75 |
| `calibration_historical_series` | Series históricas reales (datos abiertos o vigilancia agregada) para calibrar |
| `audit_simulation_logs` | Auditoría técnica: motor (CUDA o Python), semilla maestra, trabajador, tiempo, número de agentes, memoria |

Cada colección tiene validación por esquema e índices (por trabajo, réplica, escenario y experimento). **En el segundo parcial no se usó MongoDB:** los resultados se guardan en PostgreSQL (`simulation_results`, migración 014).

---

## Diseño de Redis (original)

Redis es una **memoria muy rápida** para lo que se consulta a cada momento. El diseño original contemplaba:

| Uso | Llave planeada | Detalle |
|---|---|---|
| Tokens revocados | `jwt:revoked:<jti>` | Vive lo que le quede al token |
| Intentos fallidos | `auth:failed_attempts:<usuario>` | Ventana de 15 min |
| Cola de simulaciones con prioridad | `queue:simulation:jobs` | Conjunto ordenado por prioridad y hora |
| Estado y progreso de trabajos | `job:status:<id>` | Se actualiza cada 10 días simulados; 24 h |
| Avisos en tiempo real | canal `pubsub:job_updates` | Para WebSocket |
| Caché del tablero | `cache:dashboard:<zona>:<filtro>` | 5 min |

Lo implementado es más simple (cola sin prioridades, intentos fallidos en PostgreSQL, sin pub/sub). Ver Home → *Datos: PostgreSQL y Redis*.

---

## Prototipos de interfaces

Las pantallas se diseñaron en Figma: [Prototipo de la aplicación web](https://www.figma.com/design/YVpNqSaKOCvlAQvK5Bcjgj/Aplicaci%C3%B3n-Web?t=AmPK9NobszGmgJnf-1)

## Repositorio

Repositorio organizado del primer parcial: [ChocoRolis/digital-twin-epidemic-simulator](https://github.com/ChocoRolis/digital-twin-epidemic-simulator). El código actual vive en este repositorio (`jonaxCA/A-D-M-Simulator`).

## Plan de trabajo del semestre

El plan original (diagrama de Gantt por sprints) dividía las 14 semanas así:

| Sprints | Semanas | Enfoque |
|---|---|---|
| 1‑2 | 1‑4 | **Fundación:** autenticación, catálogos básicos, usuarios, configuración de despliegue e infraestructura de desarrollo |
| 3‑5 | 5‑7 | **Servicios centrales:** vigilancia, escenarios, simulación básica, contratos API y OpenAPI |
| 6‑8 | 8‑10 | **Clientes y motor:** app Android, app de escritorio, simulación avanzada, resultados, rendimiento del motor |
| 9‑10 | 11‑12 | **Nube y consolidación:** tablero web, publicación, monitoreo, administración avanzada, despliegue en GCE, pruebas de carga |
| 11‑12 | 13‑14 | **Cierre:** exportación y reportes, confiabilidad, seguridad, cumplimiento ético, regresión y documentación final |

Detalle por requerimiento en [Trazabilidad, criterios y plan](Trazabilidad,-criterios-y-plan).
