- ¿De qué trata el proyecto?
Es un simulador de epidemias para Monterery, haces un escenario, por ejemplo cerrar escuelas o vacunar primero a los mayores de 60 y ves qué pasaría con los casos, las muertes, los hospitales y el costo
- ¿Cuál es su propósito?
Que se puedan ensayar decisiones de salud pública antes de tomarlas en la vida real, no es un modelo epidemiológico nuevo, lo que hacemos es meter uno sólido en la plataforma que un equipo pueda usar con roles, auditoría y datos de campos.
- ¿Cuantos módulos tenemos?
Son cuatro principales, la web, la app móvil, la app de escritorio y el programa de simulación. Abajo de eso están los microservicios y las bases de datos que los conectan
- ¿Cómo se conectan entre si?
Ahorita la web va directo a postgres, las apps de escritorio y móvil van a hablar con los microservicios, el escritorio en XML y el móvil en JSON, todo con jwt y redis. El programa de simulación solo recibe datos y regresa resultados, no toca la base. Ya en la versión final, todo va a pasar por los microservicios.
- ¿Qué hace el módulo web?
Tiene el tablero público, el mapa por municipio, el monitoreo, el catálogo de enfermedades, la captura de casos, los usuarios y la bitácora, también ahí se arman los escenarios, se aprueban y se comparan. Cada rol administrador, epidemiólogo, analista, capturista ve solo lo que le toca
- ¿Qué hacen cada una de las apps cliente?
La app móvil de Android es para el trabajo de campo, registrar casos con ubicación, cámara y lectura de QR, la de escritorio es para el análisis más pesado, editar escenarios, lanzar corridas por lotes y compararlas en un mapa.
- ¿Qué se guarda en cada base de datos?
Postgres guarda lo principal, usuarios, casos, enfermedades, escenarios y resultados de las corridas, redis guarda cosas temporales como sesiones, tokens y las simulaciones.
- ¿Cómo funciona el simulador?
Por ahora es un modelo matemático en epidemiología que simula la propagación de una enfermedad infecciosa dividiendo a una población por grupos de edad que avanza día por día. Le das la población, los datos de la enfermedad y las intervenciones, y te regresa cuántos se contagian, se hospitalizan, mueren o se vacunan cada día, si falta algún dato no simula.
- ¿Qué metodología usamos?
    - Scrum, con cada parcial correspondiendo a un sprint. Cada sprint se divide en forma de mini-cascada (objetivos, análisis, diseño, desglose, cronograma, cierre).
- ¿Cuándo presentamos el proyecto final por mis compañeros en PEF?
    - La fecha no cambia (23 de noviembre, grupo LJ 10am), pero mis compañeros que estén en PEF presentarán ellos solos unos días antes lo que hayamos alcanzado a desarrollar. Es decir, no es obligatorio haber terminado todo para cuando presenten nuestros compañeros del PEF.