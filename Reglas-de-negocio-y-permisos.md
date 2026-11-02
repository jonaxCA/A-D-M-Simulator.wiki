> 📄 Parte de la documentación del proyecto (versión 2.1). [← Volver al inicio](Home)

# Reglas de negocio, roles y permisos

**¿Qué es una regla de negocio?** Es una regla que el sistema **siempre** debe respetar, sin importar quién lo use o desde dónde. Por ejemplo: «nadie puede aprobar un escenario que él mismo creó». Son 32 reglas (RN‑01 a RN‑32), agrupadas por tema.

> **Historias de usuario:** el documento las referencia en un archivo aparte (*historiasDeUsuario*); se escribieron a partir de los perfiles de esta página y de los [Requerimientos funcionales](Requerimientos-funcionales).

---

## Reglas de negocio

### Roles y permisos

| ID | Regla | Afecta a |
|---|---|---|
| RN‑01 | Todo usuario tiene **exactamente un rol activo** (administrador, epidemiólogo, analista o capturista); no hay usuarios sin rol | Usuario, Rol |
| RN‑02 | Solo el **administrador** crea, desactiva o cambia el rol de otros usuarios | Usuario |
| RN‑03 | Solo un **epidemiólogo** aprueba o rechaza un escenario; quien lo creó **no puede autoaprobarlo** | Escenario |
| RN‑04 | El capturista trabaja solo desde la app Android: vigilancia de campo y vacunación; no ve escenarios ni experimentos | Caso, Vacunación |
| RN‑05 | Solo el analista crea/edita escenarios y lanza experimentos (desde escritorio) | Escenario, Experimento |
| RN‑06 | Un usuario dado de baja no puede entrar ni hacer nada, aunque su contraseña siga siendo válida | Usuario |

### Catálogos

| ID | Regla | Afecta a |
|---|---|---|
| RN‑07 | Un registro de catálogo que ya se usa (en un escenario, caso o vacunación) **no se borra, solo se desactiva** | Enfermedad, Zona, Tipo de intervención, Vacuna |
| RN‑08 | Son únicos: nombre de cada enfermedad, nombre de cada tipo de intervención y correo de cada usuario | Enfermedad, Intervención, Usuario |
| RN‑09 | Los parámetros de una enfermedad (R0, letalidad, incubación) no pueden ser negativos | Enfermedad |
| RN‑10 | No se registra un lote de vacuna ya caducado | Lote de vacuna |
| RN‑11 | No se escanea ni aplica un lote caducado, aunque se conserve por historial | Lote, Aplicación |

### Escenarios

| ID | Regla | Afecta a |
|---|---|---|
| RN‑12 | Un escenario nace en **borrador** y solo pasa a **aprobado** con revisión explícita de un epidemiólogo | Escenario |
| RN‑13 | Solo un escenario **aprobado** puede simularse | Escenario, Experimento |
| RN‑14 | Cada versión nueva recuerda de cuál partió; las anteriores no se borran | Escenario |
| RN‑15 | El XML del escenario debe validar contra el esquema antes de guardarse | Escenario |
| RN‑16 | Todo escenario tiene exactamente una enfermedad y una zona | Escenario |
| RN‑17 | En una intervención, el día de inicio ≤ día de fin | Intervención del escenario |

### Experimentos y corridas de simulación

| ID | Regla | Afecta a |
|---|---|---|
| RN‑18 | Todo experimento parte de un único escenario aprobado | Experimento |
| RN‑19 | Cada combinación de parámetros produce exactamente una corrida | Experimento, Corrida |
| RN‑20 | El detalle de una corrida (series) no va en la base relacional *(diseño original: MongoDB; hoy se guarda en `simulation_results`)* | Corrida |
| RN‑21 | Una corrida solo avanza pendiente → ejecutando → completada (o error); nunca salta pasos | Corrida |
| RN‑22 | Solo se genera reporte de un experimento con al menos una corrida completada | Reporte |

### Vigilancia de campo

| ID | Regla | Afecta a |
|---|---|---|
| RN‑23 | Todo caso lleva enfermedad y zona obligatorias | Caso |
| RN‑24 | Un caso nace **sospechoso**; confirmarlo o descartarlo lo hace un rol distinto al capturista | Caso |
| RN‑25 | Se registra el origen del caso (campo o histórico) y nunca se mezclan sin dejar constancia | Caso |
| RN‑26 | Toda foto está ligada a un caso existente | Evidencia |
| RN‑27 | Lo capturado sin señal queda «no sincronizado» hasta que el servidor lo confirme; se puede trabajar offline sin límite | Caso, Vacunación |
| RN‑28 | Al sincronizar se eliminan duplicados antes de guardar | Caso, Vacunación |

### Vacunación y auditoría

| ID | Regla | Afecta a |
|---|---|---|
| RN‑29 | Toda aplicación de vacuna usa un lote vigente y una zona del catálogo | Aplicación, Lote |
| RN‑30 | Las dosis aplicadas de un lote no superan las disponibles | Aplicación, Lote |
| RN‑31 | Todo cambio relevante (usuarios, escenarios, casos, vacunas, reportes) se registra **automáticamente** en la bitácora | Bitácora |
| RN‑32 | Un registro de la bitácora **no se puede editar ni borrar** | Bitácora |

---

## Perfiles

| Perfil | ¿Inicia sesión? | Responsabilidad principal | Herramienta |
|---|---|---|---|
| Administrador | Sí | Usuarios, roles, configuración, auditoría y operación técnica | Web |
| Epidemiólogo | Sí | Validación epidemiológica, aprobación de escenarios y revisión de resultados | Web / Escritorio |
| Analista | Sí | Escenarios, simulaciones, comparación y análisis | Web / Escritorio |
| Capturista | Sí | Captura de casos y vacunación en campo | Android |
| Usuario general | No | Ver el tablero público | Web |

## Matriz de permisos del diseño original

✓ = permitido · C = solo consulta · — = sin permiso · * = con condición

| Operación | Admin | Epid. | Analista | Capturista |
|---|:-:|:-:|:-:|:-:|
| Iniciar/cerrar sesión, recuperar contraseña | ✓ | ✓ | ✓ | ✓ |
| Gestionar usuarios y roles; revocar dispositivos/sesiones | ✓ | — | — | — |
| Consultar auditoría; configuración y respaldos | ✓ | — | — | — |
| Gestionar catálogos | ✓ | ✓ | C | C |
| Registrar casos, adjuntar evidencia, escanear lotes, registrar vacunación | — | — | — | ✓ |
| Corregir caso | — | ✓ | — | ✓* |
| Confirmar o descartar caso | — | ✓ | — | — |
| Crear / editar escenario | — | — | ✓ | — |
| Aprobar / rechazar escenario | — | ✓ | — | — |
| Publicar escenario | — | ✓* | — | — |
| Ejecutar simulación; configurar réplicas/motor; cancelar | — | — | ✓ | — |
| Consultar progreso | C | C | ✓ | — |
| Consultar resultados internos | C | ✓ | ✓ | — |
| Comparar escenarios; exportar resultados/reportes | — | ✓ | ✓ | — |
| Consultar tablero web | C | ✓ | C | — |
| Información pública | ✓ | ✓ | ✓ | ✓ |
| Monitoreo técnico | ✓ | — | — | — |

### Ajustes propuestos en el diseño

| Tema | Problema | Propuesta |
|---|---|---|
| Roles | La lista de roles no coincidía entre requerimientos | 4 perfiles autenticados: Administrador, Epidemiólogo, Analista y Capturista |
| Crear/editar escenarios | RF‑D13 decía Analista + Epidemiólogo; RN‑05 decía solo Analista | El analista crea/edita; el epidemiólogo revisa, aprueba/rechaza y publica |
| Precondición de simulación | CU‑E01 pedía «validado y publicado»; RN‑13 solo «aprobado» | Basta con **aprobado**; publicar es una acción aparte |
| Confirmar casos | RN‑24 solo decía «rol distinto al capturista» | Asignarlo al epidemiólogo |

## Lo que quedó implementado (segundo parcial)

La base tiene **4 roles** (migración 010) y el rol se revisa **en el servidor en cada petición**. Quedó así (la matriz definitiva sigue abierta, decisión **D1**):

- **Crean y editan escenarios:** Analista, Epidemiólogo y Administrador (solo el autor o un administrador puede versionar o editar).
- **Revisa (aprueba/rechaza):** solo Epidemiólogo, y nunca su propio escenario (también lo impide la base de datos).
- **Lanzan y cancelan simulaciones:** Analista y Administrador. Solo versiones aprobadas (también lo impide un trigger).
- **Registran casos y sincronizan lotes:** Capturista y Administrador.
- **Administran usuarios, roles y población:** solo Administrador.
- **Fijan costos de intervenciones:** Epidemiólogo y Administrador.
- **Tokens de servicio:** solo para que un servicio cree avisos a otro.

El detalle por servicio está en [Microservicios del segundo parcial](Microservicios-del-segundo-parcial).
