<h1>Arquitectura y stack tecnológico <em>(OBSOLETO)</em></h1>
<h2>1. Principios de diseño</h2>
<p>Cuatro reglas que explican por qué el sistema está armado así. Si en algún momento hay duda sobre dónde poner algo, se resuelve con estas.</p>
<p><strong>1. Los clientes no tocan las bases de datos.</strong> Ni la app móvil, ni la de escritorio, ni siquiera el sistema web acceden directo a PostgreSQL, MongoDB o Redis. Todo pasa por microservicios. Esto no es burocracia: es lo que evita que la misma regla de negocio esté escrita en tres lugares distintos y se desincronice.</p>
<p><strong>2. Una responsabilidad por servicio.</strong> Cada microservicio hace una cosa. Si el servicio de escenarios se cae, la captura de casos desde campo sigue funcionando.</p>
<p><strong>3. Lo lento va a una cola.</strong> Una petición HTTP responde en segundos; una simulación tarda minutos. Nunca se ejecuta trabajo pesado dentro de una petición. Se encola, se devuelve un identificador, y el cliente consulta después.</p>
<p><strong>4. El motor de simulación está aislado.</strong> No conoce HTTP, ni sesiones, ni usuarios. Solo sabe sacar trabajos de una cola y escribir resultados. Esto permite reemplazarlo completo sin tocar nada más.</p>
<hr>
<h2>2. Vista general</h2>
<pre><code>┌─────────────────────────────────────────────────────────────┐
│  CAPA DE CLIENTES                                           │
│  Sistema web (Flask+Jinja2) · Android (Kotlin) · Escritorio │
└────────────────────────┬────────────────────────────────────┘
                         │  HTTPS + JWT
┌────────────────────────▼────────────────────────────────────┐
│  PUERTA DE ENTRADA — Nginx                                  │
│  TLS, enrutamiento por ruta, límites de consumo             │
└────────────────────────┬────────────────────────────────────┘
                         │
┌────────────────────────▼────────────────────────────────────┐
│  CAPA DE MICROSERVICIOS (Flask, un contenedor c/u)          │
│  auth · catalog · scenario · simulation                     │
│  surveillance · analytics · monitoring                      │
└──────┬──────────────────────────────────┬───────────────────┘
       │                                  │
       │                          ┌───────▼────────┐
       │                          │  COLA (Redis)  │
       │                          └───────┬────────┘
       │                                  │
       │                          ┌───────▼─────────────────┐
       │                          │  MOTOR DE SIMULACIÓN    │
       │                          │  C++/CUDA · contenedor  │
       │                          └───────┬─────────────────┘
       │                                  │
┌──────▼──────────────────────────────────▼───────────────────┐
│  CAPA DE DATOS                                              │
│  PostgreSQL · MongoDB · Redis · Google Cloud Storage        │
└─────────────────────────────────────────────────────────────┘
</code></pre>
<hr>
<h2>3. Capa de clientes</h2>
<h3>3.1 Sistema web</h3>
<p><strong>Stack:</strong> Python 3.12, Flask, Jinja2, HTML5, CSS3, JavaScript, Highcharts</p>
<p>Es el núcleo administrativo. Funciona de manera independiente: si la app móvil y la de escritorio están caídas, el sistema web sigue operando.</p>
<p><strong>Sitio público</strong> (sin autenticación): descripción del proyecto, escenarios publicados, tablero de indicadores agregados de acceso libre.</p>
<p><strong>Portal privado</strong> (autenticado):</p>

Módulo | Contenido
-- | --
Tablero de control | Curvas epidémicas con Highcharts, mapa de incidencia por zona, indicadores del día
Administración de usuarios | Alta, baja, edición, restablecimiento de contraseña
Roles y permisos | Cuatro perfiles: administrador, epidemiólogo, analista, capturista
Catálogos | Enfermedades, regiones, tipos de intervención, parámetros base
Escenarios | Consulta y publicación (la edición pesada vive en escritorio)
Reportes | Generación y descarga
Bitácora de auditoría | Quién hizo qué, cuándo, desde dónde
Gestión de archivos | Evidencias, exportaciones, reportes
Notificaciones | Avisos de corridas terminadas y umbrales rebasados
Configuración | Parámetros del sistema
Registro de errores | Eventos y fallas


<p><strong>Las semanas 1 y 2 son las más importantes de todo el semestre.</strong> Si los contratos entre componentes quedan bien definidos ahí, cada quien puede trabajar en paralelo sin bloquearse. Si quedan ambiguos, el equipo se va a pasar el resto del semestre en juntas de reconciliación.</p>
<!-- notionvc: 833f973a-c214-49d3-8eeb-3e157bc72663 -->