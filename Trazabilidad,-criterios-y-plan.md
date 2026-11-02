> 📄 Parte de la documentación del proyecto (versión 2.1). [← Volver al inicio](Home) · [Requerimientos funcionales](Requerimientos-funcionales) · [Requerimientos no funcionales](Requerimientos-no-funcionales)

# Trazabilidad, criterios y plan

**En palabras simples:** esta página conecta **lo que se pidió** con **lo que se hizo**. Muestra qué requerimientos ya están listos, cuáles a medias y cuáles faltan, cómo se va a comprobar que el sistema funciona, y qué queda pendiente para el tercer parcial.

## Totales del diseño

| Prioridad | Funcionales | No funcionales |
|---|---|---|
| Alta | 62 | 98 |
| Media | 37 | 42 |
| Baja | 8 | 14 |
| **Total** | **107** | **154** |

**Total general: 261 requerimientos.**

---

## Estado actual de los requerimientos (segundo parcial)

**Leyenda:** ✅ Implementado · 🟡 Parcial (con menos alcance que el original) · ⏳ Pendiente · 📱 3.er parcial · ⛔ Fuera de alcance de este parcial

### Autenticación, catálogos y administración

| ID | Requerimiento | Estado | Dónde o por qué |
|---|---|---|---|
| RF‑A01 | Inicio de sesión | ✅ | Web (cookie) y servicio `auth` (JWT con captcha) |
| RF‑A02 | Renovación de token | ✅ | `sesiones`: refresh de un solo uso |
| RF‑A03 | Cierre de sesión con revocación | ✅ | `sesiones` |
| RF‑A04 | Gestión de roles | ✅ | 4 roles en la base |
| RF‑A05 | Matriz de permisos | 🟡 | Se aplica por rol en cada ruta |
| RF‑A06 | Auditoría | ✅ | `audit_log` en cada escritura, con usuario, IP y fecha |
| RF‑A08 | Sesiones concurrentes | ⏳ | Sin límite por cuenta |
| RF‑A09 | Verificación por dispositivo | 📱 | Depende de la app móvil |
| RF‑A10 | Recuperación de contraseña | ⏳ | Requiere envío de correo (SMTP) |
| RF‑B01 | Catálogo de enfermedades | ✅ | Web, `enfermedades` y `parametros`; baja lógica |
| RF‑B02 | Catálogo de regiones | 🟡 | 51 municipios con población y grupos de edad; sin AGEB ni hospitales |
| RF‑B03 | Catálogo de intervenciones | 🟡 | Consulta y costos; sin alta/edición de tipos |
| RF‑B08 | Importación masiva | 🟡 | Censo cargado con migraciones y scripts, no desde pantalla |
| RF‑B09 | Fuente de parámetros | ✅ | Cada parámetro exige fuente o marca de supuesto |
| RF‑B10 | Validación de rangos | ✅ | Web y `parametros` |
| RF‑L01 | Gestión de usuarios | ✅ | Web y `usuarios` |
| RF‑L02 | Asignación de roles | ✅ | Web y `roles` |
| RF‑L03 | Gestión de dispositivos | 📱 | Servicio opcional `dispositivos` |
| RF‑L04 | Forzar cierre de sesiones | 🟡 | Automático al desactivar, borrar o cambiar contraseña/rol |
| RF‑L05 | Consulta de auditoría | ✅ | Pantalla de auditoría con filtros |
| RF‑L06 | Configuración global | ⏳ | Servicio opcional `configuracion` |
| RF‑L07 | Almacenamiento | ⛔ | Sin Cloud Storage |
| RF‑L08 a L10 | Respaldos, restauración, mantenimiento | ⏳ | — |

### Vigilancia, escenarios, simulación, resultados y monitoreo

| Módulo | ✅ Implementado | 🟡 Parcial | ⏳ Pendiente / 📱 3.er parcial |
|---|---|---|---|
| **RF‑C Vigilancia** | C01 registro (web y `casos`); C08 sincronización y C14 estado (`sincronizacion`); C09 deduplicación; C10 folio de servidor | C02 coordenadas (el GPS es de la app); C12 validación de fechas, rangos y catálogo | 📱 C04 QR, C05 código de barras, C06 validación local, C07 sin conexión. ⏳ C11 edición, C13 vacunación, C15 eliminación, C16 histórico, C17 AGEB, C18 umbral |
| **RF‑D Escenarios** | D01 creación, D02 intervenciones, D03 validación, D04 versiones, D06 exportar XML, D07 importar XML con XSD, D08 duplicar, D13 restricción por rol | — | D05 comparar versiones, D09 publicación, D10 etiquetas, D11 clonación entre entornos, D12 desactivación, D14 plantillas |
| **RF‑E Simulación** | E01 lanzamiento, E02 cola asíncrona, E04 semillas, E05 progreso, E10 comparación, E11 aviso de término, E12 reproducibilidad | E06 cancelar (solo en cola); E13 candado por versión; E18 avance sin resultados intermedios | E07 reintento automático, E08 prioridad, E09 lotes, E14 estimación, E15 elegir motor, E16 recursos, E17 calibración |
| **RF‑F Resultados** | F01 curvas, F02 por edad, F05 costo, F07 Pareto, F08 superposición | F09 exportación (JSON/XML por API; CSV de casos); F10 exporta solo el mapa; F15 mapa de casos (no de simulación) | F03 por municipio, F06 mediana y banda, F11 reporte, F12 sensibilidad, F13‑F14 calibración, F16 animación, F17 compartir, F18 favoritos |
| **RF‑K Monitoreo** | K01 sondeo, K02 panel, K03 historial, K04 tiempos, K05 detección de fallos | K08 logs en texto con X‑Correlation‑ID; K09 el panel es la consola | K06 alertas, K07 recursos |

| Módulo | Estado | Detalle |
|---|---|---|
| **RF‑G Tablero web** | ✅ / 🟡 | Highcharts, mapa por municipio, filtros por periodo, enfermedad y municipio; sin capacidad hospitalaria ni widgets configurables |
| **RF‑H Escritorio** | 📱 | Ya listos los contratos XML, el XSD de escenario y la exportación/importación |
| **RF‑I Android** | 📱 | Ya listos los contratos JSON, `casos` y la sincronización de lotes |
| **RF‑J Publicación** | 🟡 | Tablero público con indicadores; las pantallas de simulación avisan que no es predicción; sin publicación de escenarios |

---

## Matriz de trazabilidad por módulo (diseño)

| Módulo | Funcionales | No funcionales relacionados |
|---|---|---|
| Autenticación | RF‑A01 a A10 | RNF‑A01, A09, D01‑D24, G01, G02 |
| Catálogos | RF‑B01 a B10 | RNF‑A01, D04, D05, G01, K01, K02 |
| Vigilancia/Captura | RF‑C01 a C18 | RNF‑A05, A08, C13, D15‑D24, E01‑E14, I01‑I18 |
| Escenarios | RF‑D01 a D14 | RNF‑A01, D04, G03, G06, K02 |
| Simulación | RF‑E01 a E18 | RNF‑A02‑A04, A13, C03, C04, D22, L16, L17, L20 |
| Resultados | RF‑F01 a F18 | RNF‑A07, A09‑A11, D21, D22, I10, I11 |
| Tablero web | RF‑G01 a G14 | RNF‑A06, A07, D06, D07, D21, E03 |
| App escritorio | RF‑H01 a H16 | RNF‑A01, D01, D11, E01, E10, G03 |
| App Android | RF‑I01 a I16 | RNF‑A08, C13, D01, D23, E01, E11, E13, G02 |
| Publicación | RF‑J01 a J08 | RNF‑D15‑D17, I05, I07‑I09, I11 |
| Monitoreo | RF‑K01 a K09 | RNF‑C05, C10, C12, J01‑J12 |
| Administración | RF‑L01 a L10 | RNF‑D03, D13, D14, D18, K08, K09 |

## Matriz por actor

| Actor | Requerimientos principales |
|---|---|
| Capturista de campo | RF‑A01, A09, C01‑C15, I01‑I16 |
| Epidemiólogo | RF‑B01‑B10, C11, C15, C17, C18, D09, D13, F13, F14 |
| Analista | RF‑D01‑D14, E01‑E18, F01‑F18, H01‑H16 |
| Tomador de decisiones | RF‑F07, F08, F11, F17, G01‑G14, J01‑J08 |
| Administrador | RF‑A04‑A10, L01‑L10, K01‑K09 |
| Público general | RF‑J01‑J08 |

## Dependencias entre módulos

```mermaid
flowchart LR
    A[RF‑A Autenticación] --> C[RF‑C Vigilancia]
    B[RF‑B Catálogos] --> C
    A --> D[RF‑D Escenarios]
    B --> D
    D --> E[RF‑E Simulación]
    E --> F[RF‑F Resultados]
    C --> G[RF‑G Tablero]
    F --> G
    TODOS[Todos los servicios] --> K[RF‑K Monitoreo]
```

---

## Criterios de aceptación (cómo sabremos que funciona)

| Módulo | Criterios |
|---|---|
| **Autenticación** | Login válido en < 1 s · un token revocado se rechaza en la siguiente petición · un Capturista no accede a operaciones de Analista · toda operación sensible queda en la bitácora |
| **Vigilancia** | Un caso capturado sin señal se sincroniza al reconectar · enviarlo dos veces no lo duplica · GPS automático · agregación por AGEB con umbral de privacidad |
| **Escenarios** | Exporta XML válido · importa un XML válido · cada edición crea versión con autor y comentario · un escenario inválido se rechaza con errores específicos |
| **Simulación** | 100 mil agentes en < 15 min (motor de referencia) · 30 réplicas producen mediana y banda · cancelar libera recursos · cada corrida registra semilla, motor y parámetros |
| **Resultados** | Curvas de casos, hospitalizados y fallecidos · costo en días‑persona · frontera con los no dominados · exportable a CSV y PNG |
| **Monitoreo** | Estado de los servicios en tiempo real · una caída se detecta en < 60 s · historial consultable |
| **Administración** | Crear usuario con rol · bitácora filtrable por usuario, fecha y operación · respaldo diario automático |

## Métricas globales de aceptación

| Métrica | Objetivo | Cómo se verifica |
|---|---|---|
| Usuarios web simultáneos | ≥ 50 sin degradación | Prueba de carga con Locust |
| Respuesta de la API (p95) | ≤ 500 ms | Monitoreo |
| Motor acelerado | 1 M de agentes en < 5 min | Benchmark |
| Disponibilidad | ≥ 99.5 % | Historial de monitoreo |
| Cobertura de pruebas | ≥ 80 % en lógica crítica | Reporte de cobertura |
| Casos sin conexión | ≥ 100 sincronizados bien | Prueba de estrés móvil |
| Escenarios comparables | ≥ 3 con frontera | Demostración final |
| Calibración | R² ≥ 0.75 contra datos históricos | Análisis de calibración |
| Documentación de API | 100 % de endpoints | OpenAPI |
| Auditoría | 100 % de operaciones sensibles | Consulta de bitácora |
| Recuperación | Servicio restaurado en < 2 min | Prueba de failover |
| Duplicados | 0 % al sincronizar | Prueba de idempotencia |

## Requerimientos por sprint (plan original)

| Sprints (semanas) | Requerimientos |
|---|---|
| 1‑2 (1‑4) · Fundación | RF‑A01‑A10, RF‑B01‑B07, RF‑L01‑L02, RNF‑H02/H04/H05, RNF‑F01/F08/F09/F10 |
| 3‑5 (5‑7) · Servicios centrales | RF‑C01‑C18, RF‑D01‑D14, RF‑E01‑E08, RNF‑G01‑G08, RNF‑F03 |
| 6‑8 (8‑10) · Clientes y motor | RF‑I01‑I16, RF‑H01‑H16, RF‑E09‑E18, RF‑F01‑F18, RNF‑A02/A03, RNF‑L16/L17 |
| 9‑10 (11‑12) · Nube y consolidación | RF‑G01‑G14, RF‑J01‑J08, RF‑K01‑K09, RF‑L03‑L10, RNF‑H01‑H15, RNF‑A06/A07 |
| 11‑12 (13‑14) · Cierre | RF‑F09‑F18, RNF‑C01‑C15, RNF‑D01‑D24, RNF‑I01‑I18, regresión y documentación final |

---

## Glosario

| Término | Significado |
|---|---|
| **AGEB** | Área Geoestadística Básica: la unidad territorial más pequeña del censo del INEGI |
| **Agente** | Una persona simulada dentro del modelo |
| **Banda de incertidumbre** | Rango entre los percentiles 25 y 75 de varias corridas: «lo más probable está entre aquí y aquí» |
| **Corrida** | Una ejecución de la simulación con una semilla específica |
| **Ensamble** | 30 a 50 corridas del mismo escenario con semillas distintas |
| **Escenario** | Conjunto de medidas con fechas e intensidades que se quiere probar |
| **Frontera de eficiencia (Pareto)** | Las opciones donde no se puede mejorar en salud sin empeorar en costo, y viceversa |
| **Intervención** | Una medida (cierre, cubrebocas, vacunación…) que cambia cómo avanza la epidemia en ciertas fechas |
| **JWT** | «Credencial» digital firmada que el sistema entrega al iniciar sesión |
| **Motor de referencia / acelerado** | Simulador en Python / en C++ con CUDA (tarjeta gráfica) |
| **Población sintética** | Población digital generada estadísticamente a partir del censo; no son personas reales |
| **R0** | Cuántas personas contagia en promedio un enfermo al inicio |
| **Semilla** | Número inicial del azar; con la misma semilla se obtiene el mismo resultado |
| **SEIR** | Modelo que divide a la población en Susceptibles, Expuestos, Infectados y Recuperados |
| **Worker / trabajador** | Programa que toma trabajos de la fila y los ejecuta |
| **X‑Correlation‑ID** | Identificador que acompaña una petición por todos los servicios, para rastrearla |

---

## Pendientes y fuera de alcance

**Fuera de alcance del segundo parcial:** apps móvil y de escritorio (3.er parcial) · MongoDB, Google Cloud Storage y Nginx · ensambles, motor CUDA y calibración · contadores y límite de peticiones en Redis.

**Pendientes:**
- Grupo de las 14:00: volver a verificar en XML, contra los contenedores, `GET /api/v1/diseases`, `parametros` con letalidad por edad y `GET /regions/{id}/age-groups`.
- Correr el recorrido de aceptación completo en la consola y guardar su resumen en `evidencias/`.
- Ejemplos de contrato de los 4 servicios de identidad, una prueba que valide todos los ejemplos contra su XSD y OpenAPI, y un `docs/contratos/README.md`.
- Probar la consola con los servicios fuera de Docker.
- Rehacer la base de pruebas local después de cada migración nueva.

**Corregido en esta entrega:**
- Claves que no pueden ser etiqueta XML (`0-19`, `80+`) ahora se escriben como `<entrada clave="…">`.
- `poblacion`: la corrección de grupos de edad fallaba siempre; ya funciona. Su conflicto de concurrencia ahora es 409.
- Migración 026: dos errores (una secuencia inexistente y un punto y coma faltante) impedían aplicarla; corregidos.
- Dos migraciones 029 en paralelo: la de `estado-servicios` pasó a 030.
- La llave del captcha se genera desde `llaves.py`.
- Todos los servicios reciben en el compose su `DATABASE_URL` con su propio rol.
- `pytest` sin carpetas daba cientos de 401; corregido fijando el secreto de pruebas.
- La consola ya puede leer el X‑Correlation‑ID y el probador manda el token cuando corresponde.

**Decisiones abiertas** (`docs/decisiones.md`):

| ID | Pregunta |
|---|---|
| D1 | Matriz de permisos definitiva, incluido quién consulta la auditoría |
| D2 | Papel del motor SEIR |
| D3 | Unidad de costo: personas‑día, pesos o ambos |
| D4 | Qué parte de escenarios queda en la web y qué en escritorio |
| D6 | Si la población de un escenario son habitantes o agentes simulados |
| D7 | Cómo corregir datos en migraciones ya aplicadas |
| D8 | Cuántas réplicas usa una comparación y cómo se resume |
