Estamos ahorita en el **parcial 3**.

El **objetivo** es crear las aplicaciones cliente restantes, el simulador epidémico basado en agentes y su integración completa en GCP.

Fechas de entrega:

- Grupo 10am: **23 de noviembre**
- Grupo 2pm: **20 de noviembre** (por los pefistas)

> 📄 Esta página resume la **Documentación de Integración de Sistemas, versión 2.1 (cierre del segundo parcial, 22/10/2026)**. Lo que aquí se describe se verificó contra la rama `2do-parcial-gpo-10am` (commit `7751d34`) y contra los contenedores levantados el 22 de octubre. Cuando el diseño original del primer parcial y la implementación no coinciden, **manda la implementación** (ver [Correcciones respecto al primer parcial](#correcciones-respecto-al-primer-parcial)).

---

## 📚 Documentación completa

Esta página es el resumen. Cada parte del documento de 150 páginas tiene su propia página en la wiki:

| # | Página | Qué encuentras ahí |
|---|---|---|
| 1 | [Análisis del problema](Análisis-del-problema) | Por qué existe el proyecto, quién lo usa, el proceso actual y sus problemas, riesgos, leyes y ética |
| 2 | [Requerimientos funcionales](Requerimientos-funcionales) | Los 107 requerimientos de lo que el sistema debe hacer (12 módulos) y los casos de uso |
| 3 | [Requerimientos no funcionales](Requerimientos-no-funcionales) | Los 154 requerimientos de rendimiento, seguridad, usabilidad, ética y tecnología |
| 4 | [Reglas de negocio y permisos](Reglas-de-negocio-y-permisos) | Las 32 reglas que siempre se cumplen, los perfiles y la matriz de permisos |
| 5 | [Diseño original (primer parcial)](Diseño-original-(primer-parcial)) | Arquitectura planeada, modelo de PostgreSQL, MongoDB, Redis, prototipos y plan de trabajo |
| 6 | [Microservicios del segundo parcial](Microservicios-del-segundo-parcial) | La ficha de cada uno de los 26 servicios: qué hace, rutas, permisos y pruebas |
| 7 | [Pruebas y evidencias](Pruebas-y-evidencias) | Las 980 pruebas automáticas y las peticiones reales que demuestran que funciona |
| 8 | [Trazabilidad, criterios y plan](Trazabilidad,-criterios-y-plan) | Qué está hecho, a medias o pendiente; criterios de aceptación; glosario; decisiones abiertas |

---

# Simulador de respuestas a epidemias locales

Proyecto en el que se arma un sistema distribuido para **monitorear y evaluar epidemias**, así como **simular posibles intervenciones** (cierre de escuelas, cubrebocas, vacunación, testeo…) para comparar cuál conviene antes de aplicarla en la población real. Está pensado para el estado de **Nuevo León** (51 municipios, más de cinco millones de habitantes).

**Equipo 5 — Integración de Aplicaciones Computacionales**

| Integrante | Grupo |
|---|---|
| Rolando Rivas Dávalos | 10:00 |
| Jonathan Correa Ascencio | 10:00 |
| Enrique Ortiz Davila | 10:00 |
| Victor Hugo Gutierrez Cavazos | 10:00 |
| Luz Colunga | 14:00 |
| Mauricio Gallardo Barbosa | 14:00 |
| Carlos Rodrigo Gómez González | 14:00 |

## ¿En qué consiste?

### El problema

Cuando hay un brote, la autoridad sanitaria tiene que decidir rápido y con información incompleta. Hoy el proceso tiene varios huecos:

- **Datos lentos y sucios:** los casos se levantan en papel y se capturan horas o días después, con errores y duplicados por doble transcripción, y sin georreferencia.
- **Análisis solo hacia atrás:** los informes son descriptivos; no hay forma de proyectar qué pasaría con una u otra medida.
- **Modelado desconectado:** el modelado lo hace un grupo académico aparte, con datos descargados, y entrega un PDF. Los supuestos no quedan versionados.
- **Sin comparación de alternativas:** se decide comparando dos opciones de forma cualitativa; el costo económico no se cuantifica y la incertidumbre se comunica con una sola curva (falsa precisión).
- **No hay ensayo:** la primera vez que se prueba una decisión es directamente sobre la población.

Ya existen modelos epidemiológicos sólidos (Covasim, EMOD, FRED), pero son scripts de investigación que corre una persona en su máquina. **Este proyecto no inventa un modelo nuevo: convierte uno sólido en una plataforma que puede operar un equipo**, con usuarios, roles, versionado, auditoría y resultados reproducibles.

### ¿Quién la usa?

| Usuario | Qué hace | Por dónde entra |
|---|---|---|
| **Capturista de campo** | Levanta casos en domicilio o punto de vacunación, muchas veces sin señal | App Android (3.er parcial) |
| **Epidemiólogo(a)** | Interpreta la situación, valida datos y **aprueba o rechaza** los escenarios | Web |
| **Analista de escenarios** | Arma hipótesis de política, **lanza simulaciones** y compara resultados | Web / app de escritorio (3.er parcial) |
| **Tomador de decisiones** | Recibe los escenarios ya comparados | Tablero web |
| **Administrador** | Usuarios, roles, catálogos y configuración | Web |
| **Público general** | Consulta indicadores agregados (sin iniciar sesión) | Tablero público |

### La decisión central: la frontera de Pareto

Cada escenario simulado tiene un **impacto en salud** (fallecimientos, hospitalizaciones, casos…) y un **costo** (lo que cuestan sus intervenciones). Al graficarlos, los escenarios del borde inferior‑izquierdo son **no dominados**: no existe otro que sea mejor en los dos ejes a la vez. Esa frontera es uno de los entregables centrales. **El sistema muestra las opciones; elegir sigue siendo responsabilidad humana.**

### Privacidad y ética (resumen)

- No se capturan nombre, CURP ni dirección exacta. La población simulada es **sintética**: ningún agente corresponde a una persona real.
- Durante el semestre solo se usan datos de prueba y series históricas públicas.
- Toda salida de simulación lleva el aviso de que **no es una predicción** ni asesoría sanitaria; es un proyecto académico.
- Marco: Ley General de Salud, NOM‑017‑SSA2‑2012 (vigilancia epidemiológica), NOM‑004‑SSA3‑2012 (expediente clínico) y las leyes de protección de datos del 20 de marzo de 2025.

---

## ¿Dónde estamos? Estado al cierre del segundo parcial

En el segundo parcial se construyeron **dos cosas que conviven**:

1. **Sistema web (monolito)** — una app Flask que se conecta directo a PostgreSQL y funciona por su cuenta (no consume los microservicios).
2. **26 microservicios** — cada uno con una sola tarea, su propio contenedor Docker, su contrato OpenAPI y sus pruebas. Reutilizan las reglas de negocio del monolito (`backend_web`) para que web, servicios y apps apliquen exactamente las mismas validaciones.

### Cifras (22 de octubre de 2026)

| Concepto | Valor |
|---|---|
| Microservicios construidos | **26** (12 del grupo de las 14:00 + 14 del de las 10:00), más la consola de pruebas |
| Operaciones REST del grupo de las 10:00 | 40, todas bajo `/api/v1/` |
| Pruebas en `microservicios/` | **880 pasan** (197 grupo 14:00 · 178 biblioteca común · 498 grupo 10:00 + consola · 7 integración sin Docker) |
| Pruebas de integración contra contenedores | **100 pasan** (33.5 s) |
| `pytest` de todo el repo | 1,329 pasan; 1 falla solo con una base de pruebas local anterior a la migración 029 |
| Peticiones reales registradas como evidencia | 105 (+ 10 lecturas de PostgreSQL, Redis y XSD) |
| Migraciones nuevas | 011 a 030 (no existe la 018) |

### ¿Qué hace el sistema web (monolito)?

Flask + plantillas Jinja2 + gráficas de Highcharts.

- **Tablero público** (sin sesión) y **tablero autenticado** con indicadores y curva epidémica.
- **Inicio de sesión** con JWT en cookie `httponly` de 8 horas; en cada petición se revisa en la base que la cuenta siga activa y conserve su rol.
- **Mapa por municipio** y monitoreo por zona, con exportación a CSV.
- **Captura de casos** («+ Nuevo reporte»), firmada por quien la registra.
- **Catálogo de enfermedades**: alta, edición, baja lógica y parámetros epidemiológicos, cada uno con su **fuente o la marca de supuesto**.
- **Regiones**: los 51 municipios de NL con población del Censo 2020 (INEGI) y corrección manual de población y grupos de edad.
- **Escenarios**: alta, versiones, duplicado, intervenciones, envío a revisión y revisión (aprobación/rechazo).
- **Simulaciones**: ejecución del motor de referencia en segundo plano, consulta de estado y reejecución con la misma semilla.
- **Comparación de corridas y gráfica costo–impacto** (frontera de Pareto), con costos unitarios por tipo de intervención.
- **Administración de usuarios y bitácora de auditoría** (solo administrador).

---

## Arquitectura

### En palabras simples

Piensa en el sistema como un **hospital bien organizado**: llegan distintas personas (capturistas, epidemiólogas, analistas, público), entran por distintas puertas (la página web, una app de celular, una app de escritorio) y adentro hay **departamentos especializados**, cada uno con una sola responsabilidad. Todo lo importante queda archivado en un lugar central.

```mermaid
flowchart LR
    U["<b>👥 Quién lo usa</b><br/><br/>Capturista de campo<br/>Epidemióloga<br/>Analista<br/>Administrador<br/>Público general"]
    A["<b>🖥️ Por dónde entra</b><br/><br/>Página web<br/>App de celular *<br/>App de escritorio *<br/>Consola de pruebas<br/><br/><i>* próximo parcial</i>"]
    S["<b>⚙️ Qué hace por dentro</b><br/><br/>🔐 Control de acceso<br/>📚 Catálogos<br/>📋 Registro de casos<br/>🧪 Escenarios<br/>📈 Simulación<br/>📊 Tablero y mapas<br/>🔔 Avisos y monitoreo"]
    D["<b>💾 Dónde se guarda</b><br/><br/>Base de datos<br/>Memoria rápida"]

    U --> A --> S --> D

    classDef usr fill:#e8f1fb,stroke:#3b82c4,color:#0b2540
    classDef app fill:#eaf7ee,stroke:#2f9e57,color:#0b2e17
    classDef srv fill:#fff4e5,stroke:#e08a1e,color:#3d2400
    classDef dat fill:#f1ecfb,stroke:#7b5cc4,color:#21123f
    class U usr
    class A app
    class S srv
    class D dat
```

**Cómo leer el diagrama (de izquierda a derecha):**

1. **Quién lo usa.** Cada persona tiene un rol y el sistema solo le deja hacer lo que le corresponde. Por ejemplo, la capturista registra casos pero no puede aprobar escenarios.
2. **Por dónde entra.** Hoy funcionan la **página web** y una **consola de pruebas** que usa el equipo. En el próximo parcial se suman la **app de celular** (para capturar casos en campo, incluso sin señal) y la **app de escritorio** (para armar y comparar escenarios).
3. **Qué hace por dentro.** En lugar de un solo programa gigante, el sistema está dividido en **26 piezas pequeñas** («servicios»). Cada una hace una sola cosa. Si una falla, las demás siguen funcionando, y es más fácil mejorar una sin tocar las otras.
4. **Dónde se guarda.** La **base de datos** guarda la información permanente (casos, escenarios, resultados). La **memoria rápida** guarda lo que se usa al momento, como quién tiene la sesión abierta y la **fila** de simulaciones pendientes.

### Los 7 departamentos del sistema

| Área | ¿Qué resuelve? | Ejemplo de uso |
|---|---|---|
| 🔐 **Control de acceso** | Verifica quién eres y qué tienes permitido hacer | Iniciar sesión; bloquear la cuenta tras 5 intentos fallidos |
| 📚 **Catálogos** | Guarda la información de referencia: enfermedades, sus datos médicos, municipios y población | Consultar cuántos habitantes tiene Monterrey por grupo de edad |
| 📋 **Registro de casos** | Recibe los casos de enfermos que se levantan en campo, sin duplicarlos | Una brigada sin señal guarda casos y los envía cuando recupera conexión |
| 🧪 **Escenarios** | Permite armar una «receta» de medidas (cierres, cubrebocas, vacunación) y que una experta la apruebe | La analista propone cerrar escuelas 30 días; la epidemióloga lo revisa |
| 📈 **Simulación** | Calcula cómo avanzaría la epidemia con esas medidas y compara opciones | Comparar «cerrar escuelas» contra «solo cubrebocas» |
| 📊 **Tablero y mapas** | Muestra indicadores, curvas y el mapa por municipio | Ver en qué municipios hay más casos esta semana |
| 🔔 **Avisos y monitoreo** | Avisa cuando algo termina y revisa que todo esté funcionando | «Tu simulación terminó»; ver qué servicio está caído |

### Cómo se usa: del problema a la decisión

Este es el recorrido principal del sistema, desde que alguien propone una medida hasta que se toma una decisión:

```mermaid
flowchart LR
    P1["<b>1. Armar</b><br/>La analista propone<br/>una combinación de<br/>medidas (ej. cerrar<br/>escuelas + cubrebocas)"]
    P2["<b>2. Revisar</b><br/>El sistema verifica<br/>que los datos<br/>tengan sentido"]
    P3["<b>3. Aprobar</b><br/>Una epidemióloga<br/>distinta la aprueba<br/>o la rechaza"]
    P4["<b>4. Simular</b><br/>El sistema calcula<br/>cómo avanzaría<br/>la epidemia"]
    P5["<b>5. Comparar</b><br/>Se ponen lado a lado<br/>varios escenarios:<br/>vidas vs. costo"]
    P6["<b>6. Decidir</b><br/>Las personas eligen;<br/>el sistema solo<br/>muestra opciones"]

    P1 --> P2 --> P3 --> P4 --> P5 --> P6
    P3 -. "si la rechaza,<br/>se corrige" .-> P1

    classDef paso fill:#eef4fb,stroke:#3b82c4,color:#0b2540
    classDef fin fill:#eaf7ee,stroke:#2f9e57,color:#0b2e17
    class P1,P2,P3,P4,P5 paso
    class P6 fin
```

- **Nadie se aprueba a sí mismo:** quien arma un escenario no puede aprobarlo; tiene que revisarlo otra persona.
- **Solo se simula lo aprobado**, para que los resultados siempre partan de algo revisado por una experta.
- **El sistema no decide:** muestra qué opciones salvan más vidas con menos costo (la «frontera de Pareto») y deja la decisión a las personas. Todo resultado lleva el aviso de que es una simulación, no una predicción.

<details>
<summary><b>🔧 Detalle técnico (para el equipo de desarrollo)</b></summary>

<br/>

- **Un puerto por servicio.** Todos escuchan en el `8000` dentro de su contenedor y publican el de su catálogo (5201 a 5262).
- **No hay pasarela / API gateway** (decisión D13). La consola —y en el 3.er parcial las apps— le preguntan a `estado-servicios` la URL de cada servicio y lo llaman directo.
- **Cómo se hablan entre sí:**
  - Los 12 del grupo de las 14:00 **no se llaman entre sí**: reutilizan las reglas de `backend_web` y comparten las sesiones por Redis.
  - Los del grupo de las 10:00 **sí se llaman por HTTP** cuando un proceso cruza servicios, usando `llamar()` de la biblioteca común (reenvía el token de la persona o usa un token de servicio, y propaga el `X-Correlation-ID`):
    - `sincronizacion` → `casos`
    - `escenarios`, `aprobacion`, `escenarios-xml` → `validacion`
    - `escenarios-xml` → `escenarios` e `intervenciones`
    - `aprobacion` y `simulador` → `notificaciones`
- **Trabajo asíncrono:** `corridas` encola en Redis y `simulador` (un trabajador en segundo plano) ejecuta. Puede haber varios simuladores en paralelo sin que dos corran la misma corrida.
- **Todos verifican el token igual**, con la misma clave y el mismo Redis, sin tener que preguntarle a `auth`.
- **Un rol de base de datos por servicio** (`svc_<servicio>`): cada servicio solo puede escribir sus propias tablas.
- **Biblioteca común `epidemia_comun`:** respuestas XML/JSON, errores estandarizados, verificación de JWT, sesiones, caché, cola y candados en Redis, llamadas entre servicios, `/health` y Swagger.

**Secuencia técnica del flujo principal:**

```mermaid
sequenceDiagram
    actor A as Analista
    actor E as Epidemióloga
    participant ESC as escenarios / intervenciones
    participant VAL as validacion
    participant APR as aprobacion
    participant COR as corridas
    participant R as Redis (cola)
    participant SIM as simulador
    participant NOT as notificaciones
    participant RES as resultados / comparacion / pareto

    A->>ESC: Crea escenario y agrega intervenciones
    ESC->>VAL: ¿Es válido?
    VAL-->>ESC: valido / errores
    A->>APR: Envía la versión a revisión
    APR->>VAL: Valida otra vez
    E->>APR: Aprueba (no puede ser la autora)
    APR->>NOT: Aviso SCENARIO_APPROVED
    A->>COR: Lanza corrida (solo versiones aprobadas)
    COR->>R: Encola {id}
    COR-->>A: 202 Encolado
    SIM->>R: BRPOP toma la corrida
    SIM->>SIM: Ejecuta el motor SEIR y guarda resultado
    SIM->>NOT: Aviso RUN_FINISHED / RUN_FAILED
    A->>RES: Consulta curvas, compara corridas y pide Pareto
```

</details>

Ficha completa de cada servicio en **[Microservicios del segundo parcial](Microservicios-del-segundo-parcial)**.

---

## Catálogo de microservicios

Todos sirven `/health`, `/docs` (Swagger UI) y `/openapi.json`. Toda escritura se registra en `audit_log` dentro de la misma transacción.

### Grupo de las 14:00 (12 servicios)

| Dominio | Servicio | Puerto | Qué hace | Responsable |
|---|---|---|---|---|
| Identidad | `auth` | 5201 | Captcha e inicio de sesión; emite el *access* y el *refresh* y abre la sesión | Luz Colunga |
| Identidad | `sesiones` | 5202 | Renueva, cierra y revoca sesiones; dice quién es la sesión actual | Luz Colunga |
| Identidad | `usuarios` | 5203 | Alta, consulta, edición, baja lógica y borrado de cuentas | Luz Colunga |
| Identidad | `roles` | 5204 | Roles con sus permisos y asignación del rol de una cuenta | Luz Colunga |
| Catálogos | `enfermedades` | 5211 | Catálogo de enfermedades con baja lógica | Mauricio Gallardo |
| Catálogos | `parametros` | 5212 | Parámetros epidemiológicos con fuente o supuesto, y si la enfermedad es simulable | Mauricio Gallardo |
| Catálogos | `regiones` | 5213 | Nuevo León y sus 51 municipios | Mauricio Gallardo |
| Catálogos | `poblacion` | 5214 | Población y grupos de edad, con control de concurrencia | Mauricio Gallardo |
| Catálogos | `tipos-intervencion` | 5215 | Tipos de intervención con el esquema de sus parámetros | Carlos Gómez |
| Analítica | `indicadores` | 5251 | Indicadores del tablero y situación por enfermedad | Carlos Gómez |
| Analítica | `series` | 5252 | Curva epidémica y series por edad y sexo | Carlos Gómez |
| Analítica | `zonas` | 5253 | Monitoreo y mapa por municipio | Carlos Gómez |

Mauricio Gallardo también construyó la **biblioteca común**.

### Grupo de las 10:00 (14 servicios + consola)

| Dominio | Servicio | Puerto | Qué hace | Responsable |
|---|---|---|---|---|
| Vigilancia | `casos` | 5221 | Registra y consulta casos. Es el **único** que escribe la tabla `cases`. Idempotente por `local_uuid` (no duplica) | Enrique Ortiz |
| Vigilancia | `sincronizacion` | 5222 | Recibe lotes de 1 a 100 casos capturados **sin conexión** en la app móvil y dice qué pasó con cada uno (creado, duplicado o rechazado) | Enrique Ortiz |
| Escenarios | `escenarios` | 5231 | Crea escenarios, agrega versiones **sin sobrescribir**, conserva el historial y los duplica | Enrique Ortiz |
| Escenarios | `intervenciones` | 5232 | Agrega, quita y ordena intervenciones de una versión en borrador, y fija su costo | Enrique Ortiz |
| Escenarios | `aprobacion` | 5233 | Manda la versión a revisión; la epidemióloga la aprueba o la rechaza | Enrique Ortiz |
| Escenarios | `validacion` | 5234 | Contrasta un escenario con las reglas y con el motor **sin guardar nada** | Enrique Ortiz |
| Escenarios | `escenarios-xml` | 5235 | Exporta e importa escenarios completos en XML validados contra `escenario.xsd` (para la app de escritorio) | Enrique Ortiz |
| Simulación | `corridas` | 5241 | Lanza, cancela y da seguimiento a corridas; las encola en Redis | Rolando Rivas |
| Simulación | `simulador` | 5242 | Trabajador en segundo plano: toma corridas de la cola, ejecuta el motor y guarda el resultado | Rolando Rivas |
| Simulación | `resultados` | 5243 | Curvas e indicadores de una corrida completada, con caché en Redis | Rolando Rivas |
| Simulación | `comparacion` | 5244 | Compara de 2 a 50 corridas lado a lado (indicadores y serie diaria) | Jonathan Correa |
| Simulación | `pareto` | 5245 | Costo contra impacto de varias corridas y su frontera de Pareto | Jonathan Correa |
| Plataforma | `notificaciones` | 5261 | Avisos para las apps: corrida terminada/fallida, versión aprobada | Rolando Rivas |
| Plataforma | `estado-servicios` | 5262 | Directorio de los 26 servicios con su URL y sondeo de su salud cada 10 s, con historial | Jonathan Correa |
| — | `consola` | 5260 | Página de pruebas: salud, Swagger, probador y recorrido de aceptación | Jonathan Correa |

Jonathan Correa también armó **Docker** (imagen base y compose completo) y las **pruebas de integración contra los contenedores**. Victor Hugo Gutierrez integró los **contratos de datos, los esquemas XSD y las pruebas de integración**.

> El detalle de cada servicio (endpoints, entradas, salidas, códigos de error, permisos y variables de entorno) está en el manual técnico (`docs/MANUAL_TECNICO.md`), el catálogo (`docs/arquitectura/microservicios.md`) y el contrato de cada uno (`docs/contratos/<servicio>/openapi.json`).

---

## Roles y permisos

La base tiene **cuatro roles**: `ADMINISTRADOR`, `EPIDEMIOLOGO`, `ANALISTA` y `CAPTURISTA`. El público general no inicia sesión. Cada cuenta tiene un solo rol, y **el rol se revisa en el servidor en cada petición** (ocultar un botón en el cliente no basta).

| Quién | Qué puede hacer |
|---|---|
| **Público (sin token)** | Captcha e inicio de sesión; consultar enfermedades, parámetros, regiones, población, tipos de intervención e indicadores; directorio y salud de servicios; descargar `scenario.xsd` |
| **Cualquier sesión** | Cerrar sesión, ver su sesión, series y zonas; ver y marcar como leídos sus avisos |
| **CAPTURISTA / ADMINISTRADOR** | Registrar casos y enviar/consultar lotes de sincronización |
| **ANALISTA / EPIDEMIOLOGO / ADMINISTRADOR** | Crear y editar escenarios e intervenciones, validar, importar/exportar XML, enviar a revisión; consultar corridas, resultados, comparaciones y Pareto |
| **ANALISTA / ADMINISTRADOR** | **Lanzar y cancelar corridas** |
| **EPIDEMIOLOGO / ADMINISTRADOR** | Editar enfermedades y parámetros; fijar el costo de un tipo de intervención; ver la bandeja de revisión |
| **Solo EPIDEMIOLOGO** | **Aprobar o rechazar** una versión |
| **Solo ADMINISTRADOR** | Usuarios y roles; corrección de población y grupos de edad |
| **Solo token de servicio** | Crear avisos en `notificaciones`; cerrar todas las sesiones de una cuenta |

Reglas que se cumplen siempre:

- **Nadie aprueba lo que creó.** Lo impide el servicio y además la base (`ck_scenario_versions_no_autoaprobacion`).
- **Solo se simula una versión aprobada.** Lo impide el servicio y además un trigger (`fn_version_aprobada`).
- Solo quien creó un escenario (o un administrador) lo versiona, edita sus intervenciones o lo envía a revisión.
- Nadie puede desactivarse, eliminarse ni quitarse el rol de administrador a sí mismo. Desactivar o eliminar una cuenta, o cambiarle la contraseña o el rol, **cierra todas sus sesiones**.
- Un lote de sincronización solo lo consulta quien lo envió.

Las versiones de un escenario pasan por: **borrador → en revisión → aprobado / rechazado**.

---

## Seguridad y JWT

- **Inicio de sesión:** captcha de un solo uso (se revisa antes que la contraseña), contraseña con **bcrypt** y **bloqueo de 15 min tras 5 intentos fallidos**. Cuenta inexistente, inactiva, bloqueada o contraseña mala responden el mismo `401` para no revelar cuál fue.
- **Access token:** JWT HS256 de **20 minutos** (`iss`, `aud`, `sub`, `roles`, `sid`, `jti`, `iat`, `nbf`, `exp`). Lleva los **roles**, no los permisos.
- **Refresh token:** de un solo uso; si alguien reutiliza uno ya rotado, se cierra la sesión completa. La sesión dura 8 horas.
- **En cada ruta protegida se verifica:** firma, emisor, audiencia, vencimiento, que el token no esté revocado, que la sesión siga abierta y el rol. Responde `401` (sin token, inválido, vencido o revocado) o `403` (rol sin permiso).
- **Token de servicio:** audiencia propia (`epidemia-interno`, 60 s) para rutas internas. Las rutas de personas lo rechazan y las internas rechazan el de una persona.
- **Aislamiento en la base:** cada servicio se conecta con su rol `svc_*` y solo escribe sus tablas. La bitácora nunca guarda tokens ni contraseñas.
- **Si Redis se cae**, las rutas protegidas responden `503` y nunca dejan pasar; las públicas siguen funcionando.

---

## Datos: PostgreSQL y Redis

### PostgreSQL — migraciones 011 a 030

| Migración | Qué cambia |
|---|---|
| 011 | La bitácora sobrevive al borrado de un usuario (`user_id` nulo) |
| 012 | Corrige claves INEGI intercambiadas de San Nicolás y Santa Catarina |
| 013 | Flujo de aprobación de versiones (borrador, en revisión, aprobado, rechazado); quien crea no aprueba |
| 014 | Resultados de simulación en PostgreSQL (`simulation_results`), motor de referencia, solo se simulan versiones aprobadas, costo unitario por tipo de intervención |
| 015, 016 | Población de los 51 municipios y de 60+ años (Censo 2020 INEGI) |
| 017, 020, 025 | Parámetros de las seis enfermedades del catálogo con su fuente o marca de supuesto; letalidad por edad |
| 019 | Corrección manual de población con autor, fecha y motivo |
| 021, 022 | Población por cinco grupos de edad |
| 023, 024 | La versión de un escenario guarda su población por edad y **congela** los parámetros de la enfermedad (decisión D5) |
| 026 | Un rol `svc_<servicio>` con permisos mínimos para cada servicio del grupo de las 14:00 |
| 027 – 030 | Roles de los 14 servicios del grupo de las 10:00 (028: `comparacion` y `pareto` de solo lectura; 029 agrega `SCENARIO_APPROVED`; 030: `estado-servicios` sin ningún permiso, solo `CONNECT`) |

La prueba `test_compose_roles_bd` se conecta como cada rol y comprueba que puede lo suyo y nada más, y que ningún rol `svc_*` es superusuario.

### Redis — para qué se usa

| Llave | Qué guarda | Dura |
|---|---|---|
| `session:<h(sid)>` | Sesión: usuario, roles, vencimiento, huella del refresh | 8 h |
| `user:<id>:sessions` | Sesiones abiertas de una cuenta | 8 h |
| `refresh:<h(rt)>` / `refresh:usado:<h(rt)>` | Refresh vigente y refresh ya rotado (para detectar reuso) | Lo que quede de sesión |
| `jwt:revoked:<jti>` | Token revocado | Lo que quede al token + 60 s |
| `captcha:<id>` | Respuesta del captcha | 300 s |
| `cache:<servicio>:<clave>` | Caché de consultas | 60 s (resultados: 300 s) |
| `queue:simulaciones` | **Cola de corridas** por ejecutar | Sin TTL |
| `lock:corrida:<versión>` | Candado para no lanzar dos veces la misma versión | Segundos |
| `job:<id>:progress` | Avance de una corrida (10, 30, 90, 100) | 24 h |
| `sync:lote:<id>` / `…:candado` | Resultado de un lote y candado anti doble procesamiento | 7 días / 300 s |
| `health:<servicio>` / `health:history:<servicio>` | Último sondeo y los últimos 30 | 30 s / 1 h |

Del `sid` y del refresh solo se guarda su huella SHA‑256. Redis corre con contraseña, persistencia AOF y `noeviction` (para no perder sesiones ni revocaciones).

---

## Contratos JSON y XML

- Todas las rutas van bajo **`/api/v1/`** y en inglés (decisión D11).
- **XML por defecto**; JSON con `?format=json` o `Accept: application/json`. Si chocan, manda `?format` (decisión D9).
- Los cuerpos pueden ir en JSON o XML según el `Content-Type`. El XML se lee con `defusedxml`, con límite de 1 MB; XML con DTD o entidades se rechaza.
- **Errores en formato RFC 7807** con un código estable: `TOKEN_AUSENTE`, `TOKEN_INVALIDO`, `TOKEN_EXPIRADO`, `TOKEN_REVOCADO`, `CREDENCIALES_INVALIDAS`, `PERMISO_INSUFICIENTE`, `NO_ENCONTRADO`, `CONFLICTO`, `DATOS_INVALIDOS`, `SERVICIO_NO_DISPONIBLE`, `ERROR_INTERNO`. Un 500 nunca expone la traza ni el SQL.
- Cada servicio tiene su contrato en `docs/contratos/<servicio>/openapi.json` con ejemplos en JSON y XML; es el mismo archivo que sirve en `/openapi.json`.
- **XSD validados con `xmlschema`** (decisión D15): tipos compartidos, error, enfermedad y parámetros (grupo 14:00); escenario, resultado de una corrida, caso, lote de sincronización y `error.xsd` (grupo 10:00).

---

## Cómo levantarlo

Todo corre **local con Docker** (en este parcial no hay GCP, Nginx ni MongoDB).

```bash
# 1. Genera infra/.env con contraseñas aleatorias (los secretos no se suben al repo)
python infra/genera_env.py

# 2. Levanta los 26 servicios + PostgreSQL 16 + Redis 7.4 + la consola
docker compose -f infra/docker-compose.yml --profile '*' up -d --build --wait

# 3. Para bajarlo
docker compose -f infra/docker-compose.yml down
```

- Hay una imagen base `epidemia/base` (Python 3.12‑slim con dependencias y código compartido). Cada servicio tiene su Dockerfile que solo copia su carpeta y su contrato, corre sin root con **waitress** en el puerto 8000 y tiene `HEALTHCHECK` cada 30 s.
- Hay un **perfil por dominio** (`identidad`, `catalogos`, `vigilancia`, `escenarios`, `simulacion`, `analitica`, `plataforma`) por si solo quieres levantar una parte.
- PostgreSQL se carga la primera vez con `infra/postgres/10-inicializa.sh` (dump, semillas y contraseñas de cada rol). PostgreSQL y Redis solo se publican en `127.0.0.1`.
- Pasos completos, incluyendo cómo correr los servicios **sin Docker**: `docs/INSTALACION.md`.

### Consola de pruebas (puerto 5260)

Mientras no existen las apps, la consola hace sus veces. Llama a cada servicio directo desde el navegador usando el directorio de `estado-servicios`.

| Pestaña | Qué hace |
|---|---|
| **Salud** | Los 26 servicios con su estado, versión y latencia; se actualiza cada 10 s y un servicio caído sale en rojo |
| **Swagger** | El contrato del servicio elegido; «Try it out» usa el token de tu sesión |
| **Probador** | Elige servicio y operación, manda el cuerpo en JSON o XML y ve código, tiempo, cabeceras y respuesta; «Copiar como curl» |
| **Recorrido** | Los 22 pasos del guion de aceptación en orden; descarga un resumen para `evidencias/` |

---

## Pruebas

```bash
# Pruebas de integración contra los contenedores
# (levanta un compose aparte con su propia base, su Redis y dos simuladores, y lo borra al terminar)
python infra/pruebas_integracion.py

# Si agregas una migración, rehace la base de pruebas local
python datos/scripts/prepara_base_pruebas.py
```

| Prueba de integración | Qué comprueba | Resultado |
|---|---|---|
| `test_compose_flujo` | Flujo completo por HTTP: sesión → escenario → intervenciones → aprobación → corrida → resultados, comparación y Pareto | 1 passed |
| `test_compose_cola` | Dos simuladores y diez corridas: cada corrida se ejecuta una sola vez | 1 passed |
| `test_compose_redis` | Apaga y prende Redis: 503 en lo protegido y se recupera solo | 1 passed |
| `test_compose_revocacion` | Logout y reuso de refresh: el token se rechaza en otro servicio | 2 passed |
| `test_compose_roles_bd` | Cada rol `svc_*` puede lo suyo y nada más | 14 passed |
| `test_compose_servicios` | Los 26 contenedores: salud en XML y JSON, contrato correcto, GET sin 5xx | 78 passed |
| `test_compose_xml` | `escenarios-xml` crea en `escenarios`; 422 con XML inválido | 3 passed |

---

## Correcciones respecto al primer parcial

| El diseño del 1.er parcial decía | Lo que realmente está implementado |
|---|---|
| 7 microservicios en Google Cloud detrás de Nginx, con MongoDB y Cloud Storage | **26 microservicios** locales con Docker; sin GCP, Nginx, MongoDB ni Cloud Storage en este parcial |
| Arquitectura sin Docker | Cada servicio en su contenedor; `infra/docker-compose.yml` levanta todo |
| Cinco perfiles | **Cuatro roles** autenticados; el público no inicia sesión |
| JWT con expiración configurable y con permisos | Access de 20 min y sesión de 8 h, fijos en código; el token lleva **roles**, no permisos |
| Cuenta bloqueada: 403 con tiempo de desbloqueo | Mismo 401 para todo; bloqueo de 15 min tras 5 intentos |
| Recuperación de contraseña y MFA | No implementados (no hay SMTP); en su lugar hay captcha |
| Contraseña de 12+ caracteres con rotación | Mínimo 8, sin rotación |
| UUID v4 y paginación por cursor | IDs enteros (`BIGSERIAL`) y paginación por `page`/`size` (o `limit`) |
| `/health/live`, `/ready`, `/database`… | Un solo `/health` por servicio (revisa PostgreSQL y Redis) |
| Ensambles de 30–50 réplicas, motor CUDA, resultados en MongoDB | **Motor SEIR de referencia en Python**; cada lanzamiento es una corrida; resultados en PostgreSQL |
| Estados borrador / publicado / archivado | **borrador / en revisión / aprobado / rechazado** |
| Municipios y AGEB con capacidad hospitalaria | 51 municipios con población y 5 grupos de edad; sin AGEB ni capacidad hospitalaria |
| Costo en días‑persona de actividad perdida | Costo unitario por tipo de intervención con su fuente; la unidad sigue pendiente (D3) |

---

## Qué falta: alcance del tercer parcial

**Quedó fuera del segundo parcial:**

- Las **apps Android y de escritorio** → se entregan en el 3.er parcial. Ya quedan listos para ellas los contratos JSON, `casos` y la sincronización de lotes (Android) y los contratos XML, el XSD de escenario y la importación/exportación (escritorio).
- **MongoDB, Google Cloud Storage y Nginx** (despliegue en GCP).
- **Ensambles de réplicas, motor CUDA/basado en agentes y calibración.**
- Contadores de operaciones y **rate limiting** en Redis.

**Pendientes técnicos:**

- Verificar en XML, contra los contenedores, los endpoints cuyo XML se corrigió (`GET /api/v1/diseases`, `parametros` con letalidad por edad, `GET /regions/{id}/age-groups`).
- Correr el recorrido de aceptación completo desde la consola y guardar su resumen en `evidencias/`.
- Ejemplos de contrato de los cuatro servicios de identidad, una prueba que valide todos los ejemplos contra su XSD y su OpenAPI, y un `docs/contratos/README.md`.
- Probar la consola con los servicios fuera de Docker.

**Decisiones abiertas** (`docs/decisiones.md`):

- **D1:** matriz de permisos definitiva (incluido quién consulta la auditoría).
- **D2:** papel del motor SEIR.
- **D3:** unidad de costo (personas‑día, pesos o ambos).
- **D4:** qué parte del trabajo con escenarios queda en la web y qué en la app de escritorio.
- **D6:** si la población de un escenario son habitantes o agentes simulados.
- **D7:** política para corregir datos en migraciones ya aplicadas.
- **D8:** cuántas réplicas usa una comparación y cómo se resume.

---

## Más documentación

¿De dónde salió la idea?

- [Ver propuesta original del profe](https://github.com/jonaxCA/A-D-M-Simulator/wiki/Propuesta-original)

¿Qué vamos a construir?

- [Ver contexto del proyecto](https://github.com/jonaxCA/A-D-M-Simulator/wiki/Contexto-Proyecto-v1.0)

Documentación del segundo parcial

- Ver el índice [📚 Documentación completa](#-documentación-completa) al inicio de esta página

¿Cómo se conectan las piezas?

- [Arquitectura v2](https://github.com/jonaxCA/A-D-M-Simulator/wiki/Arquitectura-v2)
- [Ver documentación del código fuente](https://github.com/jonaxCA/A-D-M-Simulator/blob/main/docs) — en especial `MANUAL_TECNICO.md`, `arquitectura/microservicios.md`, `arquitectura/arquitectura_v2.md`, `decisiones.md` e `INSTALACION.md`

Preguntas frecuentes

- [FAQ](https://github.com/jonaxCA/A-D-M-Simulator/wiki/FAQ)

## Tareas actuales

Checar GitHub Projects.
