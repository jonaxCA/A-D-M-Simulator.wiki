> 📄 Parte de la documentación del proyecto (versión 2.1, verificada contra la rama `2do-parcial-gpo-10am`, commit `7751d34`). [← Volver al inicio](Home)

# Microservicios del segundo parcial

**En palabras simples:** en lugar de un solo programa enorme, el sistema está partido en **26 programas pequeños** («microservicios»). Cada uno hace **una sola tarea** (por ejemplo, registrar casos o calcular la frontera de Pareto), corre en su propia «caja» (contenedor Docker) y tiene su propio permiso limitado en la base de datos. Así, si uno falla, los demás siguen funcionando, y cada uno se puede probar y mejorar por separado.

- **12 servicios** los construyó el grupo de las 14:00 (identidad, catálogos y analítica) y **14** el grupo de las 10:00 (vigilancia, escenarios, simulación y plataforma), además de la **consola de pruebas**.
- Todos reutilizan las reglas del sistema web (`backend_web`) y una **biblioteca común** (`epidemia_comun`).

## Lo que todos tienen en común

| Aspecto | Cómo es |
|---|---|
| **Tecnología** | Python 3.12 (imagen `python:3.12-slim`), Flask 3.1.3, waitress 3.0.2, PyJWT 2.7.0, redis‑py, psycopg2‑binary 2.9.12, defusedxml, xmlschema, requests |
| **Biblioteca común** | Fábrica de la app, verificación de JWT y sesión, formatos JSON/XML, errores RFC 7807, llaves de Redis, llamadas entre servicios, `/health` y Swagger |
| **Rutas fijas** | `/health` (revisa PostgreSQL y Redis), `/docs` (Swagger UI), `/openapi.json` (contrato) |
| **Formato** | XML por defecto; JSON con `?format=json` |
| **Despliegue** | Dockerfile propio `FROM epidemia/base`, usuario sin privilegios `epidemia`, `HEALTHCHECK` cada 30 s, servidor en el puerto 8000 |
| **Variables** | `JWT_SECRET_KEY`, `REDIS_URL`, `CONSOLE_ORIGIN`, `DATABASE_URL` (con su rol `svc_<servicio>`) y `SERVICIO_<NOMBRE>_URL` en los que llaman a otros |
| **Auditoría** | Toda escritura queda en `audit_log` en la misma transacción |

---

## Grupo de las 14:00 (12 servicios)

| Servicio | Puerto | Responsabilidad | Escribe en PostgreSQL | Responsable |
|---|---|---|---|---|
| `auth` | 5201 | Captcha e inicio de sesión; emite *access* y *refresh*; abre la sesión | `users` (intentos y último acceso) | Luz Colunga |
| `sesiones` | 5202 | Renueva, cierra y revoca sesiones; dice quién es la sesión actual | — (solo Redis) | Luz Colunga |
| `usuarios` | 5203 | Alta, consulta, edición, baja lógica y borrado de cuentas | `users` | Luz Colunga |
| `roles` | 5204 | Roles con permisos y asignación de rol | `user_roles` | Luz Colunga |
| `enfermedades` | 5211 | Catálogo con baja lógica | `diseases` | Mauricio Gallardo |
| `parametros` | 5212 | Parámetros con fuente o supuesto; si la enfermedad es simulable | `diseases.default_params` | Mauricio Gallardo |
| `regiones` | 5213 | Nuevo León y sus 51 municipios | — | Mauricio Gallardo |
| `poblacion` | 5214 | Población y grupos de edad, con control de concurrencia | `regions.population`, `region_age_groups`, `region_population_adjustments` | Mauricio Gallardo |
| `tipos-intervencion` | 5215 | Tipos de intervención y el esquema de sus parámetros | — | Carlos Gómez |
| `indicadores` | 5251 | Indicadores del tablero y situación por enfermedad | — | Carlos Gómez |
| `series` | 5252 | Curva epidémica y series por edad y sexo | — | Carlos Gómez |
| `zonas` | 5253 | Monitoreo y mapa por municipio | — | Carlos Gómez |

**Acceso:** público (sin sesión) para captcha, login, renovación y consultas de catálogos e indicadores; cualquier sesión para cerrar sesión, sesión actual, series y zonas; Epidemiólogo/Administrador para editar enfermedades y parámetros; solo Administrador para usuarios, roles y corrección de población; solo token de servicio para cerrar todas las sesiones de una cuenta. Nadie puede desactivarse ni quitarse el rol de administrador a sí mismo; desactivar, borrar, cambiar contraseña o rol **cierra todas las sesiones** de esa cuenta.

---

## Grupo de las 10:00 (14 servicios + consola)

Cada ficha responde: **¿qué hace?, ¿por qué existe?, ¿qué rutas tiene?, ¿quién puede usarlo?, ¿qué guarda?, ¿con quién habla?**

### 📋 Vigilancia

#### casos · puerto 5221 · Enrique Ortiz
- **Qué hace:** registra y consulta casos epidemiológicos. Es el **único** que escribe la tabla `cases`, así web, app móvil y sincronización aplican las mismas reglas.
- **Rutas:** `POST /api/v1/cases` (201; 200 si ya existía) · `GET /api/v1/cases` (filtros: enfermedad, región, estado, sexo, fechas; paginado) · `GET /api/v1/cases/{id}`
- **Datos:** obligatorios `disease_id`, `region_id`, `report_date`; opcionales `local_uuid`, `device_id`, `onset_date`, `age`, `sex` (M/F/O), `latitude`+`longitude`, `test_result`, `severity`. Un campo desconocido es 422.
- **Reglas:** catálogo vigente, fechas no futuras e inicio ≤ reporte, rangos y coordenadas. **No duplica:** si llega el mismo `local_uuid` devuelve el existente.
- **Quién:** registran Capturista y Administrador; consultan además Epidemiólogo y Analista.
- **Base:** rol `svc_casos` (027). **Pruebas:** 77 unitarias.

#### sincronizacion · puerto 5222 · Enrique Ortiz
- **Qué hace:** recibe lotes de **1 a 100 casos** capturados **sin señal** en la app y responde qué pasó con cada uno (creado, duplicado o rechazado). Reenviar el mismo lote **no duplica** nada.
- **Rutas:** `POST /api/v1/sync/cases` · `GET /api/v1/sync/batches/{batch_id}`
- **Cómo:** candado por lote en Redis → manda cada caso a `casos` con el token de quien sincroniza → guarda el resultado del lote (7 días).
- **Quién:** Capturista y Administrador; un lote solo lo consulta quien lo envió.
- **Base:** `svc_sincronizacion` (solo bitácora). **Pruebas:** 51 unitarias.

### 🧪 Escenarios

#### escenarios · puerto 5231 · Enrique Ortiz
- **Qué hace:** crea escenarios, agrega **versiones nuevas sin sobrescribir**, conserva el historial y los duplica. Así los resultados de versiones distintas nunca se mezclan.
- **Rutas:** `GET/POST /api/v1/scenarios` · `GET /api/v1/scenarios/{id}?version=` · `GET/POST /api/v1/scenarios/{id}/versions` · `POST /api/v1/scenarios/{id}/duplicate`
- **Datos:** nombre, descripción, enfermedad, región, tamaño de población, días de horizonte, infectados iniciales, estratificación por edad, política para edad desconocida, notas.
- **Quién:** Analista, Epidemiólogo y Administrador; solo el autor o un administrador versiona. Antes de guardar pasa por `validacion`. Nombre repetido por autor = 409.
- **Pruebas:** 36 unitarias.

#### intervenciones · puerto 5232 · Enrique Ortiz
- **Qué hace:** agrega, quita y ordena las medidas (vacunación, cierres, cubrebocas, testeo) de una versión en borrador y fija su **costo** (base de la comparación costo‑impacto).
- **Rutas:** `GET/POST /api/v1/versions/{id}/interventions` · `DELETE …/{id}` · `POST …/{id}/move` · `PUT …/{id}/cost`
- **Datos:** código, día inicio y fin, cobertura, cumplimiento, parámetros; costo con su fuente o marca de supuesto.
- **Reglas:** solo la versión vigente en borrador; dos del mismo tipo encimadas = 409. El costo solo lo fijan Epidemiólogo y Administrador.
- **Pruebas:** 41 unitarias.

#### validacion · puerto 5234 · Enrique Ortiz
- **Qué hace:** revisa un escenario contra las reglas y contra el motor **sin guardar nada**. Detecta antes de tiempo un escenario que el motor no podría correr.
- **Rutas:** `POST /api/v1/validate` · `GET /api/v1/versions/{id}/validation`
- **Respuesta:** `{valido, errores[], avisos[]}`. Un escenario inválido responde 200 con `valido=false` (no es un error técnico).
- **Quién:** Analista, Epidemiólogo, Administrador (no acepta tokens de servicio). Máx. 1 MiB. **Pruebas:** 28.

#### aprobacion · puerto 5233 · Enrique Ortiz
- **Qué hace:** manda la versión a revisión; la epidemióloga la **aprueba o rechaza**. Separa a quien arma el escenario de quien lo valida.
- **Rutas:** `POST /api/v1/scenarios/{id}/submit` · `POST /api/v1/scenarios/{id}/review` · `GET /api/v1/reviews/pending`
- **Reglas:** rechazar exige comentario (≤ 1,000 caracteres); revisar una versión propia = 409 (también lo impide la base). Al aprobar avisa a `notificaciones`; si el aviso falla, la aprobación se mantiene.
- **Pruebas:** 38.

#### escenarios-xml · puerto 5235 · Enrique Ortiz
- **Qué hace:** exporta e importa escenarios **completos en XML** (lo que usará la app de escritorio), validados contra `escenario.xsd`.
- **Rutas:** `GET /api/v1/scenarios/{id}/export` · `POST /api/v1/scenarios/import` (solo XML) · `GET /api/v1/schemas/scenario.xsd` (pública)
- **Cómo importa:** valida XSD → reglas → `validacion` → crea en `escenarios` e `intervenciones`. XML con DTD o entidades = 400. **Pruebas:** 49.

### 📈 Simulación

#### corridas · puerto 5241 · Rolando Rivas
- **Qué hace:** lanza, cancela y da seguimiento a simulaciones. Lanzar **no bloquea**: se encola en Redis y responde 202 al instante.
- **Rutas:** `POST /api/v1/runs` (202) · `GET /api/v1/runs` · `GET /api/v1/runs/{id}` · `POST /api/v1/runs/{id}/cancel`
- **Datos:** versión del escenario, semilla (0 a 2³¹‑1). Solo versiones **aprobadas** (409 si no). Un candado evita lanzar dos veces la misma versión a la vez.
- **Quién:** lanzan y cancelan Analista y Administrador; consulta además Epidemiólogo. **Pruebas:** 35.

#### simulador · puerto 5242 · Rolando Rivas
- **Qué hace:** es el **trabajador en segundo plano**: toma corridas de la fila, ejecuta el motor SEIR y guarda el resultado. Se pueden tener varios (el compose de pruebas levanta dos) y **nunca corren la misma corrida dos veces**.
- **Ruta:** `GET /api/v1/worker/status` (activo, corrida actual, procesadas, pendientes).
- **Progreso:** 10, 30, 90 y 100 % en Redis. Al arrancar marca como fallidas las que quedaron a medias. Avisa a `notificaciones` (terminada o fallida). **Pruebas:** 20.

#### resultados · puerto 5243 · Rolando Rivas
- **Qué hace:** entrega curvas e indicadores de una corrida terminada (con caché de 5 min). Cada respuesta lleva el **aviso de que no es una predicción**.
- **Rutas:** `GET /api/v1/runs/{id}/results` · `…/curves` · `…/indicators`. Corrida no terminada = 409. XML valida contra `resultado.xsd`. **Pruebas:** 13.

#### comparacion · puerto 5244 · Jonathan Correa
- **Qué hace:** compara de **2 a 50 corridas** lado a lado: escenario y versión, fallecimientos, pico de casos activos y su día, tasa de ataque y serie diaria. Muestra opciones; **no recomienda**.
- **Ruta:** `GET /api/v1/comparisons?runs=a,b,c`. Solo lectura. **Pruebas:** 19.

#### pareto · puerto 5245 · Jonathan Correa
- **Qué hace:** calcula **costo contra impacto** y la frontera de Pareto (las opciones que no son peores en ambas cosas a la vez).
- **Ruta:** `GET /api/v1/pareto?runs=a,b,c&metric=` con métrica: fallecimientos (por omisión), hospitalizaciones, casos acumulados, pico de casos activos o pico de hospitalizados.
- **Reglas:** mismas corridas con igual horizonte y todos los tipos de intervención con costo; si no, 422 con el motivo. **Pruebas:** 18.

### 🔔 Plataforma

#### notificaciones · puerto 5261 · Rolando Rivas
- **Qué hace:** guarda los avisos para las apps: corrida terminada/fallida, versión aprobada.
- **Rutas:** `GET /api/v1/notifications` · `POST /api/v1/notifications/{id}/read` · `POST /api/v1/notifications` (solo servicios). Cada quien ve solo los suyos. **Pruebas:** 23.

#### estado-servicios · puerto 5262 · Jonathan Correa
- **Qué hace:** es el **directorio** de los 26 servicios (dónde está cada uno) y revisa su salud **cada 10 s**, con historial. Como no hay pasarela (decisión D13), apps y consola le preguntan aquí la dirección de cada servicio.
- **Rutas públicas:** `GET /api/v1/services` · `…/services/health` · `…/services/{nombre}/history`. Solo expone direcciones y salud. **Pruebas:** 22.

#### consola · puerto 5260 · Jonathan Correa
Página de pruebas con pestañas de **Salud**, **Swagger**, **Probador** (manda peticiones JSON/XML y copia como curl) y **Recorrido** (22 pasos del guion de aceptación). Política de contenido estricta y tokens solo en memoria.

---

## Cómo se llaman entre sí

```mermaid
flowchart LR
    SY[sincronizacion] --> CA[casos]
    ES[escenarios] --> VA[validacion]
    AP[aprobacion] --> VA
    EX[escenarios-xml] --> VA
    EX --> ES
    EX --> IN[intervenciones]
    AP --> NO[notificaciones]
    CO[corridas] -- fila en Redis --> SI[simulador]
    SI --> NO
    EST[estado-servicios] -. revisa salud .-> TODOS[los 26]
```

## Permisos de cada servicio en la base de datos

| Rol | Escribe | Solo lee |
|---|---|---|
| `svc_casos` | `cases`, `audit_log` | enfermedades, regiones |
| `svc_sincronizacion` | `audit_log` | — |
| `svc_escenarios` | escenarios, versiones, intervenciones (alta), `audit_log` | catálogos, usuarios (id, nombre) |
| `svc_intervenciones` | intervenciones (todo), costo del tipo, `audit_log` | escenarios y versiones |
| `svc_validacion` | — | tablas del escenario y catálogos |
| `svc_aprobacion` | estado y revisión de la versión, `audit_log` | tablas del escenario, usuarios |
| `svc_escenarios_xml` | `audit_log` | tablas del escenario y catálogos |
| `svc_corridas` | lotes y corridas (alta; estado al cancelar), `audit_log` | escenarios, usuarios |
| `svc_simulador` | estado de corridas, `simulation_results`, `audit_log` | escenarios, intervenciones, catálogos |
| `svc_resultados` | — | resultados, corridas, escenarios, catálogos |
| `svc_notificaciones` | `notifications`, `audit_log` | — |
| `svc_comparacion`, `svc_pareto` | — (ni bitácora) | corridas, resultados, escenarios (pareto también costos) |
| `svc_estado_servicios` | — | — (solo conexión) |

Una prueba de integración se conecta como cada rol y comprueba que **puede lo suyo y nada más**, y que ninguno es superusuario.

## Diferencias entre el plan y el código

- `usuarios` y `roles` cierran sesiones directo en Redis en vez de llamar a `sesiones`.
- La verificación del token lee Redis directamente con la misma regla que `sesiones`.
- `pareto` no llama a `resultados`: lee de la base con el cálculo del sistema web (decisión del 17 de octubre).
- El costo de una intervención vive en el **tipo** de intervención: cambiarlo afecta a todas las de ese tipo.
- Excepción a «un dueño por tabla»: el estado de una corrida lo cambian `corridas` (cancelar) y `simulador` (ejecutar), siempre con transición condicionada.
