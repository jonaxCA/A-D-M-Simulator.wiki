> 📄 Parte de la documentación del proyecto (versión 2.1). [← Volver al inicio](Home) · Ver también: [Requerimientos funcionales](Requerimientos-funcionales) · [Trazabilidad, criterios y plan](Trazabilidad,-criterios-y-plan)

# Requerimientos no funcionales

**¿Qué es un requerimiento no funcional?** No dice *qué* hace el sistema, sino *qué tan bien* debe hacerlo: qué tan rápido, qué tan seguro, qué tan disponible, con qué tecnologías, respetando qué leyes. El diseño original definió **154 requerimientos no funcionales** en 12 grupos.

> Varios cambiaron en la implementación (por ejemplo, no se usó Google Cloud, Nginx ni MongoDB en el segundo parcial). Ver Home → *Correcciones respecto al primer parcial* y [Trazabilidad, criterios y plan](Trazabilidad,-criterios-y-plan).

| Grupo | Tema | En palabras simples |
|---|---|---|
| RNF‑A | Rendimiento | Qué tan rápido responde |
| RNF‑B | Escalabilidad | Cómo crece si hay más usuarios o datos |
| RNF‑C | Disponibilidad y confiabilidad | Que no se caiga y que no pierda datos |
| RNF‑D | Seguridad | Que solo entre quien debe y los datos estén protegidos |
| RNF‑E | Usabilidad | Que sea fácil de usar |
| RNF‑F | Mantenibilidad | Que sea fácil de corregir y mejorar |
| RNF‑G | Interoperabilidad | Que las piezas «hablen el mismo idioma» |
| RNF‑H | Portabilidad y despliegue | Que se pueda instalar en distintas máquinas |
| RNF‑I | Cumplimiento y ética | Leyes, privacidad y uso responsable |
| RNF‑J | Observabilidad | Poder ver qué está pasando por dentro |
| RNF‑K | Almacenamiento y datos | Cómo se guardan los datos |
| RNF‑L | Restricciones de implementación | Tecnologías obligatorias y límites del proyecto |

---

## RNF‑A · Rendimiento

| ID | Requerimiento | Meta |
|---|---|---|
| RNF‑A01 | Respuesta de la API estándar (p95) | ≤ 500 ms |
| RNF‑A02 | Motor acelerado: 1 año con 1 millón de agentes | ≤ 5 min |
| RNF‑A03 | Motor de referencia: 100 mil agentes | ≤ 15 min |
| RNF‑A04 | Conjunto de 50 réplicas (motor acelerado) | ≤ 60 min |
| RNF‑A05 | Ingesta de casos | ≥ 100 por segundo |
| RNF‑A06 | Usuarios web simultáneos sin degradación | ≥ 50 |
| RNF‑A07 | Carga del tablero con caché | ≤ 3 s |
| RNF‑A08 | Sincronizar lote de 100 casos | ≤ 30 s |
| RNF‑A09 | Consulta de resultados | ≤ 2 s |
| RNF‑A10 | Exportar series (365 días × 10 métricas) | ≤ 10 s |
| RNF‑A11 | Dibujar el mapa de incidencia | ≤ 5 s |
| RNF‑A12 | Búsqueda en catálogos | ≤ 300 ms |
| RNF‑A13 | Corridas simultáneas | ≥ 4 trabajadores |
| RNF‑A14 | Responder al encolar una simulación | ≤ 1 s |
| RNF‑A15 | Servir curvas desde caché | ≤ 200 ms |

## RNF‑B · Escalabilidad

| ID | Requerimiento |
|---|---|
| RNF‑B01 | Servicios escalables horizontalmente, sin estado local |
| RNF‑B02 | Varios trabajadores del motor leyendo la misma cola |
| RNF‑B03 | Base de datos particionable por fecha o región |
| RNF‑B04 | Límites máximos documentados (agentes, corridas, tamaño de archivo) |
| RNF‑B05 | Ante sobrecarga, sacrificar primero lo no crítico |
| RNF‑B06 | Resultados que se puedan ampliar sin reescribirlos |
| RNF‑B07 | Índices pensados para ≥ 10 millones de casos |
| RNF‑B08 | Cola con prioridades y reparto justo entre usuarios |
| RNF‑B09 | Encender/apagar trabajadores según demanda |
| RNF‑B10 | Redis con réplicas y particionamiento |

## RNF‑C · Disponibilidad y confiabilidad

| ID | Requerimiento | Meta |
|---|---|---|
| RNF‑C01 | Disponibilidad del sistema web | ≥ 99.5 % |
| RNF‑C02 | La caída de un servicio no afecta a los demás | Aislamiento total |
| RNF‑C03 | Reintento de trabajos fallidos | Hasta 3 |
| RNF‑C04 | La cola no se pierde si Redis reinicia | Persistencia |
| RNF‑C05 | Respaldo diario de PostgreSQL | Pérdida máx. 24 h |
| RNF‑C06 | Recuperación ante desastre | ≤ 4 h |
| RNF‑C07 | Nada crítico solo en caché | — |
| RNF‑C08 | Si MongoDB cae, la captura sigue (PostgreSQL) | Degradación parcial |
| RNF‑C09 | Verificación de integridad de archivos | SHA‑256 |
| RNF‑C10 | «Circuit breaker» ante dependencias externas | — |
| RNF‑C11 | Revisiones de salud continuas | Cada 30 s |
| RNF‑C12 | Recuperar un servicio caído | ≤ 2 min |
| RNF‑C13 | Sincronización idempotente (reintentar no duplica) | — |
| RNF‑C14 | Sin punto único de falla (Nginx, BD, cola) | Alta disponibilidad |
| RNF‑C15 | Logs estructurados en JSON | Formato uniforme |

## RNF‑D · Seguridad

| ID | Requerimiento |
|---|---|
| RNF‑D01 | Tráfico externo cifrado (TLS 1.2+) |
| RNF‑D02 | Datos sensibles cifrados en reposo |
| RNF‑D03 | Secretos en Google Secret Manager, nunca en el código |
| RNF‑D04 | Toda entrada validada contra un esquema |
| RNF‑D05 | Consultas parametrizadas (contra inyección SQL) |
| RNF‑D06 | Protección contra XSS (escapado y CSP) |
| RNF‑D07 | Tokens CSRF en formularios web |
| RNF‑D08 | Límite de peticiones por usuario (Flask‑Limiter) |
| RNF‑D09 | Bases y servicios sin IP pública; solo Nginx expuesto |
| RNF‑D10 | Firewall restrictivo |
| RNF‑D11 | JWT firmado, expiración ≤ 24 h, refresh separado |
| RNF‑D12 | Tokens revocados verificados en Redis en cada petición |
| RNF‑D13 | Mínimo privilegio: cada servicio solo ve lo que necesita |
| RNF‑D14 | Auditoría de toda operación sensible (usuario, hora, IP, recurso) |
| RNF‑D15 | Sin nombre, CURP ni dirección exacta |
| RNF‑D16 | Coordenadas exactas restringidas por rol; agregación con umbral |
| RNF‑D17 | Archivos solo por URL firmada con expiración |
| RNF‑D18 | Escaneo de dependencias vulnerables |
| RNF‑D19 | Verificación en dos pasos opcional para administradores |
| RNF‑D20 | Contraseñas de 12+ caracteres con rotación |
| RNF‑D21 | Encabezados de seguridad HTTP |
| RNF‑D22 | Población simulada sintética |
| RNF‑D23 | Datos del celular cifrados (SQLCipher o similar) |
| RNF‑D24 | Fotografías visibles solo para roles autorizados |

## RNF‑E · Usabilidad

| ID | Requerimiento |
|---|---|
| RNF‑E01 | Toda la interfaz en español |
| RNF‑E02 | Misma paleta, tipografía y componentes en web, móvil y escritorio |
| RNF‑E03 | Web adaptable a celular |
| RNF‑E04 | Accesibilidad básica: contraste, etiquetas, teclado |
| RNF‑E05 | Confirmación visual de cada acción en < 1 s |
| RNF‑E06 | Errores entendibles y con sugerencia |
| RNF‑E07 | Un capturista nuevo usa la app sin entrenamiento largo |
| RNF‑E08 | Manual de usuario por aplicación |
| RNF‑E09 | Ayuda contextual en campos complejos |
| RNF‑E10 | Atajos de teclado en escritorio |
| RNF‑E11 | La app indica claramente si hay conexión |
| RNF‑E12 | Datos grandes se muestran poco a poco, sin bloquear |
| RNF‑E13 | Botones táctiles de ≥ 48 dp |
| RNF‑E14 | Preparado para varios idiomas |

## RNF‑F · Mantenibilidad

| ID | Requerimiento |
|---|---|
| RNF‑F01 | Código en Git con flujo de ramas |
| RNF‑F02 | Repositorio con estructura estándar por capa |
| RNF‑F03 | Documentación OpenAPI/Swagger |
| RNF‑F04 | Pruebas unitarias ≥ 80 % en lógica crítica |
| RNF‑F05 | Pruebas de integración de flujos completos |
| RNF‑F06 | Pruebas de contrato entre servicios |
| RNF‑F07 | CI con GitHub Actions (linter, pruebas, build) |
| RNF‑F08 | Cada componente en su contenedor Docker |
| RNF‑F09 | `docker-compose.yml` levanta todo |
| RNF‑F10 | Configuración por variables de entorno |
| RNF‑F11 | Migraciones de base de datos versionadas |
| RNF‑F12 | Logs con X‑Correlation‑ID |
| RNF‑F13 | Código autodocumentado |
| RNF‑F14 | Sin dependencias circulares |
| RNF‑F15 | Cada servicio se actualiza sin afectar a los demás |
| RNF‑F16 | Parámetros operativos fuera del código |
| RNF‑F17 | Pruebas de regresión automatizadas |
| RNF‑F18 | Linter para Python, Kotlin y C++ |

## RNF‑G · Interoperabilidad

| ID | Requerimiento |
|---|---|
| RNF‑G01 | API REST versionada bajo `/api/v1/` |
| RNF‑G02 | Android consume JSON |
| RNF‑G03 | Escritorio consume XML |
| RNF‑G04 | Mismo esquema en dos formatos según lo pida el cliente |
| RNF‑G05 | Documentación OpenAPI de todos los endpoints |
| RNF‑G06 | `scenario.xsd` define el contrato de escenarios |
| RNF‑G07 | JSON Schema para trabajo y resultado del motor |
| RNF‑G08 | CSV para tablas, XML para escenarios, JSON para la API |
| RNF‑G09 | Ambos motores leen y escriben el mismo formato |
| RNF‑G10 | HTTPS; WebSocket opcional para avisos |
| RNF‑G11 | Fechas ISO 8601 |
| RNF‑G12 | Texto en UTF‑8 |
| RNF‑G13 | Identificadores UUID v4 |
| RNF‑G14 | Paginación por cursor |
| RNF‑G15 | Formato de error uniforme |

## RNF‑H · Portabilidad y despliegue

| ID | Requerimiento |
|---|---|
| RNF‑H01 | Docker en cualquier máquina del equipo |
| RNF‑H02 | Producción en Google Compute Engine |
| RNF‑H03 | Servicios y bases en red privada |
| RNF‑H04 | Secretos inyectados desde Secret Manager |
| RNF‑H05 | Entorno local reproducible con docker‑compose |
| RNF‑H06 | GPU solo para el motor acelerado |
| RNF‑H07 | VM principal y VM con GPU separadas |
| RNF‑H08 | Entornos dev, staging y producción |
| RNF‑H09 | Imágenes construibles en cualquier máquina |
| RNF‑H10 | Volver a una versión anterior de cualquier servicio |
| RNF‑H11 | Sin amarrarse a un proveedor de nube |
| RNF‑H12 | Almacenamiento compatible con S3 |
| RNF‑H13 | Funciona en Windows, macOS y Linux |
| RNF‑H14 | Imágenes de menos de 1 GB |
| RNF‑H15 | Todo el sistema arranca en < 5 min |

## RNF‑I · Cumplimiento y ética

| ID | Requerimiento |
|---|---|
| RNF‑I01 | Ley General de Salud |
| RNF‑I02 | NOM‑017‑SSA2‑2012 (vigilancia epidemiológica) |
| RNF‑I03 | NOM‑004‑SSA3‑2012 (expediente clínico) |
| RNF‑I04 | Leyes de protección de datos (2025) |
| RNF‑I05 | Sin nombre, CURP ni dirección exacta |
| RNF‑I06 | Población simulada sintética |
| RNF‑I07 | Publicar solo con un mínimo de casos por zona |
| RNF‑I08 | Leyenda: proyecto académico, no asesoría |
| RNF‑I09 | Supuestos completos en todo resultado publicado |
| RNF‑I10 | Costo en días‑persona, no en pesos por vida |
| RNF‑I11 | Nunca una curva sin banda de incertidumbre |
| RNF‑I12 | Captura con conocimiento del propósito |
| RNF‑I13 | Derecho al olvido |
| RNF‑I14 | Retener datos crudos solo lo necesario |
| RNF‑I15 | En desarrollo, solo datos sintéticos o públicos |
| RNF‑I16 | Las decisiones de política son humanas |
| RNF‑I17 | Toda decisión trazable a sus supuestos |
| RNF‑I18 | Limitaciones y sesgos del modelo documentados |

## RNF‑J · Observabilidad

| ID | Requerimiento |
|---|---|
| RNF‑J01 | X‑Correlation‑ID en toda petición |
| RNF‑J02 | Una operación rastreable por todos los servicios |
| RNF‑J03 | Métricas de negocio (casos/hora, simulaciones/día, errores) |
| RNF‑J04 | Métricas técnicas (CPU, memoria, disco, red) |
| RNF‑J05 | Endpoints de salud en todos los servicios |
| RNF‑J06 | Logs en JSON con hora, servicio, nivel, correlación y mensaje |
| RNF‑J07 | Alertas por umbral |
| RNF‑J08 | Panel de monitoreo en tiempo real |
| RNF‑J09 | Historial de incidentes |
| RNF‑J10 | Origen de cada dato: fuente, fecha, usuario |
| RNF‑J11 | Métricas de simulación (tiempo, réplicas, fallos) |
| RNF‑J12 | Motor, parámetros y semilla registrados por corrida |

## RNF‑K · Almacenamiento y datos

| ID | Requerimiento |
|---|---|
| RNF‑K01 | Integridad referencial en PostgreSQL |
| RNF‑K02 | Escenarios y catálogos versionados |
| RNF‑K03 | MongoDB para series diarias de simulación |
| RNF‑K04 | Resultados inmutables una vez escritos |
| RNF‑K05 | Caché con expiración |
| RNF‑K06 | Archivar datos antiguos en GCS |
| RNF‑K07 | Retención configurable por tipo de dato |
| RNF‑K08 | Evitar duplicados desde el origen |
| RNF‑K09 | Respaldo diario verificado |
| RNF‑K10 | Resultados toleran consistencia eventual |
| RNF‑K11 | Datos transaccionales con consistencia fuerte |
| RNF‑K12 | Archivos fuera de la base; solo referencias |
| RNF‑K13 | Series comprimidas |
| RNF‑K14 | Índices según las consultas reales |
| RNF‑K15 | Series históricas particionables por periodo |

## RNF‑L · Restricciones de implementación

| ID | Restricción | ID | Restricción |
|---|---|---|---|
| RNF‑L01 | Python 3.12 | RNF‑L16 | Motor acelerado en C++20 y CUDA 12 |
| RNF‑L02 | Flask | RNF‑L17 | Motor de referencia con NumPy/Numba |
| RNF‑L03 | Jinja2 | RNF‑L18 | Android: Room, Retrofit, WorkManager |
| RNF‑L04 | Android en Kotlin | RNF‑L19 | Android: CameraX y ML Kit |
| RNF‑L05 | Escritorio con PySide6 | RNF‑L20 | Meta: 1 millón de agentes |
| RNF‑L06 | PostgreSQL | RNF‑L21 | Alcance: Nuevo León |
| RNF‑L07 | MongoDB | RNF‑L22 | Duración: 14 semanas |
| RNF‑L08 | Redis | RNF‑L23 | Equipo de estudiantes |
| RNF‑L09 | Google Cloud (GCE, GCS, Secret Manager) | RNF‑L24 | Sin convenio institucional |
| RNF‑L10 | Docker obligatorio | RNF‑L25 | Solo datos de prueba o públicos |
| RNF‑L11 | Nginx como puerta de entrada | RNF‑L26 | Doble propósito: investigación y materia |
| RNF‑L12 | Highcharts | RNF‑L27 | Población sintética desde INEGI |
| RNF‑L13 | OpenAPI/Swagger | RNF‑L28 | Calibración contra una ola epidémica real |
| RNF‑L14 | Pruebas de carga con Locust | RNF‑L29 | Tres clientes: web, Android y escritorio |
| RNF‑L15 | CI con GitHub Actions | RNF‑L30 | Siete microservicios *(hoy son 26)* |
