> 📄 Parte de la documentación del proyecto (versión 2.1, 22/10/2026). [← Volver al inicio](Home)

# Análisis del problema

## Resumen en una frase

Cuando aparece un brote, las autoridades de salud tienen que decidir **rápido, con información incompleta y sin poder ensayar**. Este proyecto les da una herramienta para **capturar datos de campo al instante, simular qué pasaría con distintas medidas y comparar opciones** antes de aplicarlas a la población real.

## ¿Por qué es difícil decidir en una epidemia?

- **El tiempo juega en contra:** una epidemia crece de forma exponencial; esperar a tener más certeza cuesta contagios.
- **Ninguna opción es gratis:** cerrar actividades tiene costo económico; no cerrar tiene costo en vidas.
- **No hay ensayo:** la primera vez que se toma una decisión es directamente sobre la población real.

Ya existen modelos computacionales sólidos (**Covasim, EMOD, FRED**), pero son programas de investigación que corre una sola persona en su computadora. **Este proyecto no propone un modelo epidemiológico nuevo:** convierte uno sólido en una **plataforma que puede usar un equipo**, pensada para **Nuevo León** (más de 5 millones de habitantes, más de una decena de municipios conurbados, mucha movilidad y gran diferencia entre zonas).

> Las organizaciones mencionadas **no tienen convenio** con el proyecto; sirven para fundamentar los perfiles y requerimientos, pero no participan.

## Organizaciones de referencia

| Papel | Organizaciones |
|---|---|
| **Operador destinatario** (quien usaría el sistema) | Secretaría de Salud de Nuevo León, Comité Estatal de Vigilancia Epidemiológica (CEVE), jurisdicciones sanitarias y sus comités (COJUVE), unidades médicas y brigadas de campo |
| **Aportantes de datos** | INEGI (censo por AGEB para la población sintética), Dirección General de Epidemiología / SINAVE (series históricas), IMSS e ISSSTE (capacidad hospitalaria), Secretaría de Educación estatal, autoridades municipales de movilidad |
| **Marco regulatorio** | Secretaría de Salud federal, Consejo de Salubridad General, Secretaría Anticorrupción y Buen Gobierno (autoridad en protección de datos desde 2025), COFEPRIS/COEPRIS, OPS/OMS |

## Usuarios principales

| Usuario | Qué hace | Herramienta |
|---|---|---|
| **Capturista de campo** | Levanta casos en domicilio o punto de vacunación, a menudo sin señal | App Android |
| **Epidemiólogo** | Interpreta la situación, valida la calidad de los datos y la calibración; puede **vetar** un resultado | Web / escritorio |
| **Analista de escenarios** | Construye hipótesis de política, lanza ensayos y compara resultados; usuario intensivo | App de escritorio |
| **Tomador de decisiones** | Recibe escenarios ya comparados | Tablero web |
| **Administrador** | Usuarios, roles, catálogos y configuración | Web |
| **Público general** | Indicadores agregados y escenarios publicados | Sitio público |

## Cómo se trabaja hoy (proceso actual)

1. **Detección y notificación:** la unidad médica levanta el estudio epidemiológico y lo notifica a la jurisdicción; de ahí al nivel estatal y federal.
2. **Búsqueda activa en campo:** brigadas con formatos en **papel**, capturados horas o días después.
3. **Concentración y análisis:** se limpian duplicados a mano y se hace un informe periódico, descriptivo y hacia atrás.
4. **Modelado:** se encarga a un grupo académico que trabaja aparte, con datos descargados, y entrega un PDF.
5. **Deliberación:** el comité combina evidencia, capacidad hospitalaria y costo estimado de forma **cualitativa**.
6. **Comunicación y seguimiento:** el efecto de la medida se juzga mirando las curvas siguientes, **sin poder comparar contra lo que habría pasado sin ella**.

## Problemas del proceso actual

- Retraso en la captura en papel, y errores y duplicados por doble transcripción.
- Sin georreferencia (no se sabe exactamente dónde está cada caso).
- Análisis solo descriptivo, sin capacidad de anticipar.
- Modelado desconectado del resto de la información; supuestos implícitos y no versionados.
- No se comparan alternativas de forma sistemática; el costo económico se trata de forma cualitativa.
- La incertidumbre se comunica con una sola curva, lo que da **falsa precisión**.
- No hay registro de quién cambió qué; herramientas de un solo usuario; información fragmentada entre áreas.
- No se pueden ensayar escenarios y el conocimiento se pierde cuando rota el personal.

## Qué información captura el sistema (6 módulos)

| Módulo | Datos |
|---|---|
| **Vigilancia** | Folio local y de servidor, edad, sexo, municipio y AGEB, fecha de inicio de síntomas, cuadro clínico, hospitalización, desenlace, resultado de laboratorio, coordenadas, evidencia fotográfica y datos de captura |
| **Vacunación** | Lote escaneado por QR, caducidad, cantidad de dosis aplicadas |
| **Catálogos** | Enfermedades con parámetros base y su fuente, regiones, tipos de intervención, capacidad hospitalaria, parámetros de costo |
| **Escenarios** | Definición, calendario de intervenciones con fechas e intensidad, versiones con autor y comentario |
| **Simulación** | Datos de cada corrida (escenario, semilla, motor, tiempos, usuario), series diarias completas e indicadores resumen |
| **Operación** | Usuarios, roles, dispositivos, sesiones, bitácora de auditoría, eventos y errores |

## Decisiones que el sistema ayuda a tomar

Suspensión de clases y su calendario · reducción de aforos · prioridad de vacunación · capacidad de pruebas y aislamiento · flexibilización de medidas · asignación de recursos · riesgo de saturación hospitalaria · validez del modelo · estrategia de comunicación.

### La frontera de Pareto (la gráfica central)

Cada escenario se dibuja en una gráfica con dos ejes: **daño a la salud** y **costo**. Los escenarios del borde inferior‑izquierdo son **«no dominados»**: no existe otro que sea mejor en ambas cosas a la vez; para mejorar en una, hay que empeorar en la otra. Esa gráfica es uno de los entregables centrales. **Elegir la política, calibrar el modelo y publicar siguen siendo decisiones humanas.**

## Qué se puede automatizar

Captura digital validada en el punto de levantamiento · georreferencia automática · lectura de QR de lotes y código de barras de kits · cola local y reenvío sin conexión · eliminación de duplicados por folio del dispositivo · agregación por AGEB y grupo de edad · curvas e indicadores · lanzamiento de 30 a 50 repeticiones de una simulación · mediana y banda de incertidumbre · calibración · cálculo de costo y frontera · versiones de escenarios · bitácora de auditoría · alertas por umbral · reportes · revisión de que los servicios estén funcionando.

## Riesgos

**Del uso del sistema:**
- Confundir **simulación con predicción** y confiar de más por una mala calibración.
- Usar el sistema solo para justificar una decisión ya tomada.
- Mala calidad del dato de campo, subregistro y **fuga de datos personales**.
- Sesgo territorial cuando la búsqueda de casos es desigual entre zonas.
- Reidentificar personas por coordenadas exactas en zonas poco pobladas.
- Políticas eficientes en total pero **injustas** en cómo se reparte el costo.
- Depender de un solo componente; perder registros antes de sincronizar.

**Del proyecto:**
- Que el motor acelerado (C++/CUDA) no llegue a tiempo. *Mitigación:* dos motores detrás del mismo contrato.
- Que no exista serie histórica con el detalle necesario.

## Marco legal, ética y privacidad

**Leyes y normas:** Ley General de Salud · NOM‑017‑SSA2‑2012 (vigilancia epidemiológica) · NOM‑004‑SSA3‑2012 (expediente clínico) · nuevas leyes de protección de datos del **20 de marzo de 2025**, que abrogaron la ley de 2010 y pasaron la autoridad del INAI a la Secretaría Anticorrupción y Buen Gobierno.

**Como los datos de salud son sensibles:**
- No se capturan **nombre, CURP ni dirección exacta**.
- La población simulada es **sintética**: ningún agente corresponde a una persona real.
- Lo público se muestra **agregado por AGEB** y solo si hay un número mínimo de casos.
- La coordenada exacta solo la ven ciertos roles y queda registrado quién la consulta.
- Las fotos van a un almacenamiento con enlaces firmados que caducan.
- Durante el semestre solo se usan **datos de prueba** y series históricas públicas.

**Ética:** el costo económico se mide en **días‑persona de actividad perdida, no en pesos** (no se le pone precio a la vida). Todo escenario publicado va con sus supuestos y toda salida aclara que es un **proyecto académico, no asesoría sanitaria**.

## Beneficios esperados

- El dato tarda **minutos en lugar de días**, con menos errores y duplicados, y permite análisis por zona (AGEB).
- Anticipar deja de depender de una sola persona: el equipo puede comparar **decenas de escenarios en vez de dos**, con el balance salud‑economía desglosado y la incertidumbre comunicada con honestidad.
- Cualquier corrida es **reproducible y auditable**; varios usuarios con roles; vigilancia, hospitales, vacunación y modelado en una sola vista.
- Las decisiones se pueden **ensayar antes de aplicarse**, el conocimiento sobrevive a la rotación de personal y explorar una alternativa más cuesta poco.

> Para la materia, el algoritmo complejo y el alto volumen de datos no son añadidos artificiales: **son el corazón del sistema**.
