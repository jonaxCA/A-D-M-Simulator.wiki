> 📄 Parte de la documentación del proyecto (versión 2.1). [← Volver al inicio](Home) · Ver también: [Requerimientos no funcionales](Requerimientos-no-funcionales) · [Trazabilidad, criterios y plan](Trazabilidad,-criterios-y-plan)

# Requerimientos funcionales

**¿Qué es un requerimiento funcional?** Es algo concreto que el sistema **debe poder hacer** (por ejemplo, «registrar un caso» o «exportar un escenario»). El diseño original definió **107 requerimientos funcionales** en 12 módulos, más **casos de uso** que describen paso a paso cómo los usa una persona.

> El estado real de cada uno (implementado, parcial, pendiente o del 3.er parcial) está en [Trazabilidad, criterios y plan](Trazabilidad,-criterios-y-plan). Donde la implementación cambió el diseño, manda la implementación (ver Home → Correcciones).

| Módulo | Qué cubre | Cantidad |
|---|---|---|
| RF‑A | Autenticación y control de acceso | 9 |
| RF‑B | Catálogos y configuración | 6 |
| RF‑C | Vigilancia epidemiológica (captura de campo) | 18 |
| RF‑D | Gestión de escenarios | 14 |
| RF‑E | Simulación y procesamiento | 18 |
| RF‑F | Resultados y análisis | 18 |
| RF‑G | Tablero de control (web) | 14 |
| RF‑H | Aplicación de escritorio | 16 |
| RF‑I | Aplicación Android | 16 |
| RF‑J | Publicación y comunicación | 8 |
| RF‑K | Monitoreo del sistema | 9 |
| RF‑L | Administración del sistema | 10 |

Prioridad: **A** = alta · **M** = media · **B** = baja.

---

## RF‑A · Autenticación y control de acceso

| ID | Requerimiento | Descripción | Prioridad |
|---|---|---|---|
| RF‑A01 | Inicio de sesión | Usuario y contraseña; emite un JWT con expiración configurable | A |
| RF‑A02 | Renovación de token | Renovar el JWT sin volver a autenticarse | A |
| RF‑A03 | Cierre de sesión | Revocar el token activo invalidándolo en Redis | A |
| RF‑A04 | Gestión de roles | Perfiles: Administrador, Epidemiólogo, Analista, Capturista (y Público sin sesión) | A |
| RF‑A05 | Matriz de permisos | Permisos diferenciados por rol para cada operación | A |
| RF‑A06 | Registro de auditoría | Usuario, fecha, hora, IP y operación en cada acción sensible | A |
| RF‑A08 | Sesiones concurrentes | Configurar el máximo de sesiones activas por usuario | B |
| RF‑A09 | Verificación por dispositivo | La app móvil registra un identificador único por dispositivo | M |
| RF‑A10 | Recuperación de contraseña | Restablecer contraseña con un flujo seguro | A |

**Caso de uso CU‑A01 · Autenticación** (todos los usuarios registrados): el usuario ingresa credenciales → se validan contra PostgreSQL → se verifica que la cuenta esté activa → se emite el JWT → se registra la sesión en Redis → se responde con token y perfil. *Alternativos:* credenciales inválidas (401 genérico); cuenta bloqueada; token previo vigente (renovación).

## RF‑B · Catálogos y configuración

| ID | Requerimiento | Descripción | Prioridad |
|---|---|---|---|
| RF‑B01 | Catálogo de enfermedades | Alta/edición con parámetros base: transmisibilidad, incubación, duración de infecciosidad, letalidad por edad, fracción asintomática | A |
| RF‑B02 | Catálogo de regiones | Municipios y AGEB con población y capacidad hospitalaria | A |
| RF‑B03 | Catálogo de intervenciones | Tipos con parámetros: cierre escolar, aforo, cubrebocas, vacunación, testeo | A |
| RF‑B08 | Importación masiva | Importar datos censales (INEGI) en CSV/JSON | A |
| RF‑B09 | Fuente de parámetros | Cada parámetro indica su fuente (documento, estudio o supuesto) | M |
| RF‑B10 | Validación de rangos | Parámetros dentro de rangos biológicamente plausibles | A |

**CU‑B01 · Alta de enfermedad** (Epidemiólogo, Administrador): captura → validación de rangos → validación de parámetros obligatorios → guardado con versión inicial → registro en bitácora. Resultado: enfermedad disponible para escenarios.

## RF‑C · Vigilancia epidemiológica (captura de campo)

| ID | Requerimiento | Descripción | Prioridad |
|---|---|---|---|
| RF‑C01 | Registro de caso | Folio, edad, sexo, municipio, AGEB, inicio de síntomas, cuadro clínico, laboratorio | A |
| RF‑C02 | Georreferenciación | GPS automático del lugar de captura | A |
| RF‑C03 | Evidencia fotográfica | Adjuntar fotos (CameraX) | M |
| RF‑C04 | Escaneo de QR | Leer QR de lotes de vacuna (ML Kit) | A |
| RF‑C05 | Código de barras | Leer códigos de kits de prueba | M |
| RF‑C06 | Validación local | Validar en el celular: obligatorios, rangos, fechas | A |
| RF‑C07 | Modo sin conexión | Guardar casos en el teléfono (Room) sin señal | A |
| RF‑C08 | Sincronización posterior | Reenviar pendientes automáticamente (WorkManager) | A |
| RF‑C09 | Deduplicación | Evitar duplicados con el folio local del dispositivo | A |
| RF‑C10 | Folio de servidor | Asignar folio único al recibir cada caso | A |
| RF‑C11 | Edición de caso | Corregir datos de un caso ya registrado | M |
| RF‑C12 | Validación semántica | Coherencia: inicio de síntomas ≤ captura, edad válida | A |
| RF‑C13 | Registro de vacunación | Dosis aplicadas asociadas a un lote escaneado | A |
| RF‑C14 | Estado de sincronización | Mostrar qué registros faltan por enviar | A |
| RF‑C15 | Eliminación con justificación | Marcar un caso como erróneo con motivo | M |
| RF‑C16 | Datos históricos | Cargar series históricas para calibración | A |
| RF‑C17 | Consolidación por AGEB | Agregar casos por AGEB para el modelo | A |
| RF‑C18 | Umbral de publicación | No publicar AGEB con menos de N casos (privacidad) | A |

**CU‑C01 · Captura sin conexión** (Capturista): abre formulario → la app valida → genera folio local (UUID + hora) → toma GPS → guarda como «pendiente» → al volver la señal se envía → el servidor asigna folio oficial → queda «sincronizado». *Alternativos:* envío duplicado (el servidor lo descarta por folio local); error de validación (la app muestra errores).

## RF‑D · Gestión de escenarios

| ID | Requerimiento | Descripción | Prioridad |
|---|---|---|---|
| RF‑D01 | Creación de escenario | Enfermedad, población objetivo, región y calendario de intervenciones | A |
| RF‑D02 | Intervenciones programadas | Tipo, inicio, fin, intensidad y grupo objetivo | A |
| RF‑D03 | Validación de escenario | Fechas coherentes, intensidad 0‑100 %, al menos una intervención | A |
| RF‑D04 | Versionado | Cada edición crea versión con autor, fecha y comentario | A |
| RF‑D05 | Comparación de versiones | Mostrar diferencias entre versiones | M |
| RF‑D06 | Exportación XML | Exportar según `scenario.xsd` | A |
| RF‑D07 | Importación XML | Importar desde XML validado | A |
| RF‑D08 | Duplicación | Duplicar un escenario como punto de partida | M |
| RF‑D09 | Publicación | El epidemiólogo marca un escenario como publicado | M |
| RF‑D10 | Etiquetado | Etiquetas como «agresivo», «moderado», «reactivo» | B |
| RF‑D11 | Clonación entre entornos | Pasar un escenario de prueba a producción | B |
| RF‑D12 | Desactivación | Desactivar sin borrar | M |
| RF‑D13 | Restricción por rol | Solo analistas y epidemiólogos crean/editan | A |
| RF‑D14 | Plantillas | Plantillas predefinidas («cierre total», «apertura gradual») | M |

<details><summary><b>Ejemplo del XML de escenario del diseño original</b></summary>

```xml
<scenario version="1.0">
  <metadata>
    <name>Escenario de cierre escolar</name>
    <version>3</version>
    <comment>Se ajusta aforo a 50%</comment>
  </metadata>
  <disease>
    <id>covid-19</id>
    <params><beta>0.35</beta><incubation_mean>5.2</incubation_mean><infectious_mean>7.0</infectious_mean></params>
  </disease>
  <population>
    <region>zmm-monterrey</region><target>1000000</target><seed_initial_infected>100</seed_initial_infected>
  </population>
  <interventions>
    <intervention id="1"><type>school_closure</type><start_day>7</start_day><end_day>45</end_day><intensity>1.0</intensity></intervention>
    <intervention id="2"><type>capacity_reduction</type><start_day>14</start_day><end_day>60</end_day><intensity>0.5</intensity></intervention>
    <intervention id="3"><type>vaccination</type><start_day>30</start_day><end_day>120</end_day><intensity>0.85</intensity><target_group>age_60_plus</target_group></intervention>
  </interventions>
</scenario>
```

El formato implementado en el segundo parcial es `escenario.xsd` (en español), servido en `/api/v1/schemas/scenario.xsd`.
</details>

## RF‑E · Simulación y procesamiento

| ID | Requerimiento | Descripción | Prioridad |
|---|---|---|---|
| RF‑E01 | Lanzamiento | Lanzar una corrida o un conjunto de corridas desde escritorio o web | A |
| RF‑E02 | Encolamiento asíncrono | Encolar sin bloquear la respuesta | A |
| RF‑E03 | Número de réplicas | Configurar repeticiones por escenario (30‑50) | A |
| RF‑E04 | Semillas | Cada réplica recibe una semilla derivada de una maestra | A |
| RF‑E05 | Progreso | Porcentaje de avance de cada corrida | A |
| RF‑E06 | Cancelación | Cancelar un trabajo en cola o en ejecución | M |
| RF‑E07 | Reintento automático | Reintentar corridas fallidas (máx. 3) | M |
| RF‑E08 | Prioridad en cola | Marcar trabajos como prioritarios | B |
| RF‑E09 | Lanzamiento por lotes | Encolar decenas de escenarios a la vez | A |
| RF‑E10 | Comparación posterior | Comparar escenarios completados | A |
| RF‑E11 | Notificación de término | Avisar al usuario (web y push) | A |
| RF‑E12 | Reproducibilidad | Registrar escenario + semilla + versión del motor | A |
| RF‑E13 | Límite de concurrencia | Limitar corridas simultáneas según recursos | M |
| RF‑E14 | Estimación de tiempo | Tiempo estimado basado en corridas previas | B |
| RF‑E15 | Selección de motor | Motor de referencia (Python) o acelerado (CUDA) | M |
| RF‑E16 | Validación de recursos | Rechazar corridas que excedan la memoria | M |
| RF‑E17 | Calibración | Barrido de calibración sobre parámetros | A |
| RF‑E18 | Resultados intermedios | Guardar parciales para recuperarse de fallos | M |

**CU‑E01 · Lanzar un conjunto de simulaciones** (Analista): elige escenario → configura réplicas y motor → la app envía la petición → el servicio valida y crea el registro «encolado» → manda el trabajo a la cola de Redis → responde de inmediato → un trabajador lo toma («ejecutando») y reporta avance → guarda resultados → «completado» → se notifica al analista.

## RF‑F · Resultados y análisis

| ID | Requerimiento | Descripción | Prioridad |
|---|---|---|---|
| RF‑F01 | Curvas diarias | Casos nuevos, activos, hospitalizados, fallecidos acumulados | A |
| RF‑F02 | Desglose por edad | Grupos 0‑17, 18‑29, 30‑59, 60+ | A |
| RF‑F03 | Desglose geográfico | Por municipio | A |
| RF‑F04 | Indicadores resumen | Pico, día del pico, tasa de ataque, días‑cama | A |
| RF‑F05 | Estimación de costo | Días‑persona de actividad económica perdida | A |
| RF‑F06 | Mediana y banda | Mediana y percentiles 25‑75 de un conjunto de corridas | A |
| RF‑F07 | Frontera de eficiencia | Gráfica muertes vs. costo con frontera de Pareto | A |
| RF‑F08 | Superposición de curvas | Varios escenarios en la misma gráfica | A |
| RF‑F09 | Exportación de datos | CSV y JSON | A |
| RF‑F10 | Exportación gráfica | PNG y PDF | M |
| RF‑F11 | Reporte automático | PDF con hallazgos | M |
| RF‑F12 | Sensibilidad | Efecto de variar un parámetro | M |
| RF‑F13 | Comparación con datos reales | Curva simulada contra serie histórica | A |
| RF‑F14 | Métricas de calibración | Error cuadrático medio y R² | A |
| RF‑F15 | Mapa de incidencia | Mapa 2D por zona | A |
| RF‑F16 | Animación temporal | Evolución diaria animada en el mapa | M |
| RF‑F17 | Compartir resultados | Compartir con tomadores de decisión | M |
| RF‑F18 | Favoritos | Marcar resultados favoritos | B |

**CU‑F01 · Construir la frontera de eficiencia** (Analista, Tomador de decisiones; mínimo 3 escenarios completados): seleccionar escenarios → obtener resultados → calcular mediana de muertes y costo → identificar los no dominados → gráfica interactiva → explorar y exportar.

## RF‑G · Tablero de control (web)

| ID | Requerimiento | Descripción | Prioridad |
|---|---|---|---|
| RF‑G01 | Tablero principal | Indicadores clave en tiempo real | A |
| RF‑G02 | Gráficas interactivas | Highcharts (zoom, tooltip, filtros) | A |
| RF‑G03 | Mapa de calor | Incidencia por zona con escala de color | A |
| RF‑G04 | Filtros temporales | 7, 30, 90 días o personalizado | A |
| RF‑G05 | Filtros geográficos | Municipio, AGEB o corredor | A |
| RF‑G06 | Filtros demográficos | Edad y sexo | M |
| RF‑G07 | Capacidad hospitalaria | Ocupación actual y tendencia | A |
| RF‑G08 | Alertas por umbral | Avisos al superar umbrales | A |
| RF‑G09 | Actualización automática | Sin recargar toda la página | M |
| RF‑G10 | Responsive | Legible en celular | M |
| RF‑G11 | Acceso por rol | Más detalle para más permisos | A |
| RF‑G12 | Exportación | Vista como imagen o PDF | M |
| RF‑G13 | Widgets configurables | Elegir qué indicadores ver | B |
| RF‑G14 | Modo comparación | Simulación junto a datos reales | A |

## RF‑H · Aplicación de escritorio

| ID | Requerimiento | Descripción | Prioridad |
|---|---|---|---|
| RF‑H01 | Autenticación propia | Pantalla de login con JWT | A |
| RF‑H02 | Editor visual | Editor gráfico de escenarios con línea de tiempo | A |
| RF‑H03 | Línea de tiempo | Calendario visual con barras de intervenciones | A |
| RF‑H04 | Arrastrar y soltar | Mover intervenciones sobre la línea de tiempo | M |
| RF‑H05 | Guardado XML | Guardar escenarios localmente en XML validado | A |
| RF‑H06 | Sincronización | Subir/bajar escenarios del servidor | A |
| RF‑H07 | Lanzamiento por lotes | Lanzar varios escenarios a la vez | A |
| RF‑H08 | Cola visible | Trabajos en cola, ejecutando y terminados | A |
| RF‑H09 | Descarga de resultados | Para análisis sin conexión | M |
| RF‑H10 | Comparador visual | Superponer curvas | A |
| RF‑H11 | Frontera de eficiencia | Pareto local | A |
| RF‑H12 | Mapa 2D | Incidencia por zona | M |
| RF‑H13 | Reportes | PDF/imprimibles | M |
| RF‑H14 | Bitácora local | Registro de actividades | B |
| RF‑H15 | Notificaciones | Aviso de escritorio al terminar una corrida | M |
| RF‑H16 | Trabajo sin conexión | Editar offline y sincronizar después | B |

## RF‑I · Aplicación Android

| ID | Requerimiento | Descripción | Prioridad |
|---|---|---|---|
| RF‑I01 | Login con JWT | Con renovación automática | A |
| RF‑I02 | Casos pendientes | Lista de casos locales sin sincronizar | A |
| RF‑I03 | Formulario de captura | Con validación local completa | A |
| RF‑I04 | Geolocalización | Automática con corrección manual | A |
| RF‑I05 | Cámara | Evidencia con CameraX | M |
| RF‑I06 | Escaneo QR/barras | Lotes de vacuna y kits | A |
| RF‑I07 | Sin conexión total | Captura, guardado y cola de envío | A |
| RF‑I08 | Sincronización automática | WorkManager con reintento exponencial | A |
| RF‑I09 | Notificaciones push | Alertas y asignaciones | M |
| RF‑I10 | Estado de envío | Pendiente, enviando, sincronizado, error | A |
| RF‑I11 | Filtros | Por fecha, zona y estado | M |
| RF‑I12 | Edición | Casos pendientes o recientes | M |
| RF‑I13 | Seguridad local | Cifrar datos sensibles en el teléfono | A |
| RF‑I14 | Registro de dispositivo | Identificador único al primer arranque | A |
| RF‑I15 | Límite de almacenamiento | Borrar evidencias ya sincronizadas | M |
| RF‑I16 | Un dispositivo a la vez | Un usuario en un solo dispositivo | M |

## RF‑J · Publicación y comunicación

| ID | Requerimiento | Descripción | Prioridad |
|---|---|---|---|
| RF‑J01 | Sitio público | Sin autenticación, información general | M |
| RF‑J02 | Escenarios publicados | Con sus supuestos | M |
| RF‑J03 | Indicadores agregados | Sin datos sensibles | M |
| RF‑J04 | Leyenda académica | Aclarar que es proyecto académico | A |
| RF‑J05 | Supuestos visibles | Supuestos y limitaciones de cada escenario | A |
| RF‑J06 | Notas de versión | Cambios entre versiones de datos | B |
| RF‑J07 | Incertidumbre | Siempre banda, **nunca curva única** | A |
| RF‑J08 | Exportación para prensa | Gráficas en alta resolución | B |

## RF‑K · Monitoreo del sistema

| ID | Requerimiento | Descripción | Prioridad |
|---|---|---|---|
| RF‑K01 | Sondeo de salud | Revisar todos los servicios cada 30 s | A |
| RF‑K02 | Panel de estado | Disponible, degradado o caído | A |
| RF‑K03 | Historial | Historial de disponibilidad | M |
| RF‑K04 | Tiempo de respuesta | Promedio por servicio | M |
| RF‑K05 | Detección de fallos | En BD, Redis, MongoDB, almacenamiento | A |
| RF‑K06 | Alertas | Avisar cuando un servicio cae | A |
| RF‑K07 | Recursos | CPU, memoria y disco | M |
| RF‑K08 | Registro de errores | Centralizado | A |
| RF‑K09 | Panel de administrador | Vista con más detalle | M |

## RF‑L · Administración del sistema

| ID | Requerimiento | Descripción | Prioridad |
|---|---|---|---|
| RF‑L01 | Usuarios | Crear, editar, desactivar y eliminar | A |
| RF‑L02 | Roles | Cambiar el rol de un usuario | A |
| RF‑L03 | Dispositivos | Revocar acceso de un celular | M |
| RF‑L04 | Sesiones | Forzar cierre de sesiones | M |
| RF‑L05 | Auditoría | Consultar la bitácora con filtros | A |
| RF‑L06 | Configuración global | Umbrales y límites | M |
| RF‑L07 | Almacenamiento | Gestionar archivos en Cloud Storage | B |
| RF‑L08 | Respaldos | Respaldos automáticos de PostgreSQL | A |
| RF‑L09 | Restauración | Restaurar desde respaldo | M |
| RF‑L10 | Mantenimiento | Modo mantenimiento con aviso | B |
