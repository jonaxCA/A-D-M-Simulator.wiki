<h1>Simulador de respuesta a epidemias v1.0 (OBSOLETO)</h1>
<h2>1. Resumen ejecutivo</h2>
<h3>Qué vamos a construir</h3>
<p>Una plataforma que permite <strong>ensayar decisiones de salud pública antes de tomarlas</strong>.</p>
<p>El usuario define un escenario (&quot;¿qué pasa si cerramos escuelas en la semana 3 y vacunamos primero a mayores de 60?&quot;), el sistema simula cómo se propagaría la epidemia bajo esa decisión, y devuelve resultados comparables: cuántos casos, cuántas muertes, cuánta saturación hospitalaria, cuánto costo económico.</p>
<p>No es un solo programa: es un sistema con tres formas de usarse (web, móvil y escritorio) conectadas a un motor de simulación.</p>
<h3>El problema que resuelve</h3>
<p>Cuando llega una crisis sanitaria, las decisiones se toman con información incompleta y sin forma de comparar alternativas. Las herramientas que existen para esto tienen un problema en común: <strong>son scripts de investigación</strong>. Las corre un investigador, en su máquina, desde una terminal. Nadie más del equipo puede usarlas, no hay control de quién cambió qué supuesto, y no hay manera de meter datos frescos del campo.</p>
<p>Nuestra aportación no es inventar un modelo epidemiológico nuevo. Es tomar un modelo sólido y <strong>convertirlo en una plataforma que un equipo real puede operar</strong>: con roles y permisos, con captura de datos desde campo, con historial auditable y con despliegue reproducible en la nube.</p>
<h3>Qué lo hace distinto</h3>
<ul>
<li><strong>Modelo basado en agentes.</strong> Simulamos personas individuales, no promedios poblacionales. Eso permite representar hogares, escuelas, trabajos y movilidad — cosas que los modelos clásicos no capturan.</li>
<li><strong>Datos reales de campo.</strong> La app móvil permite que brigadistas capturen casos geolocalizados, lo que alimenta la calibración del modelo. La mayoría de los simuladores académicos usan datos sintéticos o históricos descargados.</li>
<li><strong>Multiusuario con roles.</strong> Epidemiólogo, analista, capturista y tomador de decisiones ven cosas distintas y pueden hacer cosas distintas.</li>
<li><strong>Comparación sistemática.</strong> No corre un escenario: corre decenas y los grafica juntos para que se vea el balance entre salud y costo.</li>
</ul>
<h3>Doble propósito</h3>
<p>Este proyecto se entrega simultáneamente para prácticas de investigación y para la materia de Integración de Aplicaciones Computacionales. Esto <strong>no reduce el trabajo a la mitad</strong> — reduce la duplicación de documentación y presentaciones, alrededor de un 15-20%. Lo asumimos con los ojos abiertos.</p>
<p>La materia exige una arquitectura específica (web en Flask, microservicios REST, app Android, app de escritorio, PostgreSQL/MongoDB/Redis, despliegue en Google Cloud). Esa arquitectura no es un impuesto: <strong>es exactamente lo que convierte el simulador en plataforma</strong>, que es nuestra aportación de investigación.</p>
<h3>Alcance del semestre</h3>
<p><strong>Sí entra:</strong></p>
<ul>
<li>Motor de simulación basado en agentes, ~1 millón de agentes, zona metropolitana de Monterrey</li>
<li>Población sintética construida a partir de datos censales abiertos (INEGI)</li>
<li>Calibración contra una ola epidémica histórica real</li>
<li>Intervenciones modelables: cierres, aforo, vacunación, testeo y aislamiento, cubrebocas</li>
<li>Comparación de escenarios con frontera de costo-beneficio</li>
<li>Los tres clientes (web, Android, escritorio) y la infraestructura completa en la nube</li>
</ul>
<p><strong>No entra — queda como trabajo futuro:</strong></p>
<ul>
<li>Visualización inmersiva 3D (Unreal Engine, salas de proyección)</li>
<li>Escala global multi-país</li>
<li>Aprendizaje por refuerzo para optimizar políticas automáticamente</li>
<li>Poblaciones sintéticas con perfiles psicológicos</li>
<li>Cómputo distribuido multi-nodo</li>
</ul>
<p>Esta reducción es deliberada. La propuesta original abarcaba varios problemas de investigación abierta, cada uno de escala doctoral. Lo que queda sigue siendo un proyecto fuerte y, sobre todo, <strong>terminable en catorce semanas</strong>.</p>
<h3>Entregable final</h3>
<p>Un sistema desplegado y funcionando, con datos reales cargados, capaz de correr una demostración en vivo: capturar un caso desde el celular, verlo aparecer en el tablero web, lanzar tres escenarios desde la app de escritorio y comparar sus resultados.</p>
<hr>
<h2>2. Funcionamiento del simulador</h2>
<p>Esta sección explica el corazón epidemiológico del sistema. Es la parte que hace el trabajo real; todo lo demás existe para alimentarla o para mostrar lo que produce.</p>
<h3>2.1 La idea básica: simular personas, no promedios</h3>
<p>Los modelos epidemiológicos clásicos (SIR, SEIR) dividen a la población en cajas: <em>susceptibles</em>, <em>expuestos</em>, <em>infectados</em>, <em>recuperados</em>, y usan ecuaciones para mover gente de una caja a otra. Son rápidos y útiles, pero asumen que <strong>todos tienen la misma probabilidad de encontrarse con todos</strong>. En la realidad no es así: convives mucho más con tu familia que con alguien del otro lado de la ciudad.</p>
<p>Nosotros usamos un <strong>modelo basado en agentes</strong>. Creamos un millón de individuos digitales, cada uno con sus propias características, sus propios contactos y su propio estado de salud. La epidemia no se calcula con una ecuación: <strong>emerge</strong> de millones de interacciones individuales.</p>
<p>Esto cuesta mucho más cómputo, pero permite responder preguntas que el modelo clásico no puede: ¿sirve más cerrar escuelas o reducir aforo en transporte? Un modelo de cajas no distingue entre esas dos cosas. El nuestro sí.</p>
<h3>2.2 Qué es un agente</h3>
<p>Cada agente representa a una persona y carga con:</p>

Atributo | Ejemplo
-- | --
Edad | 34 años
Hogar | Hogar #182 340, con otras 4 personas
Ocupación | Trabaja en el sector servicios
Zona | AGEB específica del área metropolitana
Estado de salud | Susceptible / Expuesto / Infeccioso / Recuperado
Nivel de cumplimiento | Qué tanto respeta las medidas (0 a 1)


<p>El <strong>nivel de cumplimiento</strong> de cada agente modula el efecto: una medida al 100% en el papel no da 100% en la realidad.</p>
<p>Un <strong>escenario</strong> es simplemente un conjunto de intervenciones con sus fechas y parámetros. Es lo que el analista arma y guarda desde la app de escritorio.</p>
<h3>2.7 Por qué hay que correr cada escenario muchas veces</h3>
<p>El modelo es <strong>estocástico</strong>: usa números aleatorios. Dos corridas del mismo escenario dan resultados distintos, igual que dos brotes reales idénticos no evolucionarían igual.</p>
<p>Por eso cada escenario se corre entre 30 y 50 veces con semillas diferentes, y se reporta la <strong>mediana con una banda de incertidumbre</strong>, no un número solo. Un resultado de una sola corrida no significa nada.</p>
<p>Esto también explica por qué el sistema necesita una cola de trabajos: un escenario no es una simulación, son cincuenta.</p>
<h3>2.8 Qué produce el simulador</h3>
<p>Por cada corrida:</p>
<ul>
<li>Curvas diarias: casos nuevos, casos activos, hospitalizados, fallecidos acumulados</li>
<li>Desglose por zona geográfica y por grupo de edad</li>
<li>Indicadores resumen: altura del pico, día del pico, tasa de ataque final, días-cama hospitalaria acumulados</li>
<li>Estimación de costo: días-persona de actividad económica perdida, más el costo directo de las intervenciones aplicadas</li>
</ul>
<p>Los dos últimos son clave: <strong>sin un eje económico no se puede comparar nada</strong>, porque la política que salva más vidas siempre es &quot;cerrar todo indefinidamente&quot;.</p>
<h3>2.9 Calibración: hacer que el modelo se parezca a la realidad</h3>
<p>Un simulador sin calibrar es un videojuego. La calibración es lo que lo hace defendible.</p>
<p>El procedimiento:</p>
<ol>
<li>Tomamos una ola epidémica histórica real de la zona metropolitana, con datos abiertos.</li>
<li>Corremos el modelo variando los parámetros que no conocemos con certeza (principalmente la transmisibilidad base y el factor de subregistro de casos).</li>
<li>Medimos qué tanto se parece cada curva simulada a la curva real.</li>
<li>Nos quedamos con el conjunto de parámetros que mejor reproduce lo que efectivamente pasó.</li>
</ol>
<p>A partir de ahí, ese modelo calibrado es el que se usa para explorar escenarios hipotéticos.</p>
<p>Los datos que capturen los brigadistas desde la app móvil sirven para recalibrar con información fresca, que es la parte que ninguna herramienta existente hace bien.</p>
<h3>2.10 Comparación de escenarios</h3>
<p>Cada escenario, una vez corrido, se resume en dos números: <strong>muertes</strong> y <strong>costo económico</strong>.</p>
<p>Si graficamos todos los escenarios en un plano con esos dos ejes, se forma una nube de puntos. El borde inferior-izquierdo de esa nube es la <strong>frontera de eficiencia</strong>: son los escenarios donde no puedes mejorar en muertes sin empeorar en costo, ni al revés.</p>
<p>Todo lo que quede arriba y a la derecha de esa frontera es una política que <strong>está siendo superada por otra en ambos criterios</strong> — no hay razón para elegirla.</p>
<p>Esa gráfica es el entregable central del proyecto. No le dice al tomador de decisiones qué hacer: le muestra cuáles son sus opciones reales y qué está intercambiando en cada una.</p>
<hr>
<h2>Secciones pendientes de este documento</h2>
<ul>
<li>Arquitectura del sistema y los tres clientes</li>
<li>Módulo de microservicios, datos y nube</li>
<li>Reparto de trabajo y cronograma por sprints</li>
<li>Decisiones técnicas abiertas</li>
</ul>
<!-- notionvc: c6ee76d4-b9e4-44d7-8327-0599af65c04f -->