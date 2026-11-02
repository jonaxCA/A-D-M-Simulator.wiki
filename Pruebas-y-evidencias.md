> 📄 Parte de la documentación del proyecto (versión 2.1, 22/10/2026). [← Volver al inicio](Home)

# Pruebas y evidencias

**En palabras simples:** las pruebas son programas que revisan automáticamente que el sistema haga lo que debe (y que **rechace** lo que no debe). Las evidencias son **peticiones reales** hechas al sistema funcionando, con su respuesta, para demostrar que cada servicio trabaja como se documentó.

## Resultados al 22 de octubre de 2026

| Conjunto | Pruebas | Resultado |
|---|---|---|
| 12 servicios del grupo de las 14:00 | 197 | ✅ Pasan |
| Biblioteca común (contratos, XSD, CORS, llaves, consistencia) | 178 | ✅ Pasan |
| 14 servicios del grupo de las 10:00 y la consola | 498 | ✅ Pasan |
| Integración sin Docker (identidad y guardas del compose) | 7 | ✅ Pasan |
| **Total en `microservicios/`** | **880** | ✅ **880 passed** |
| Integración contra los contenedores | 100 | ✅ **100 passed en 33.5 s** |
| Todo el repositorio (sistema web, motor y servicios) | 1,330 | 1,329 passed · 1 falla* |

\* La única que falla es `test_acepta_scenario_approved` y **solo** en una base de pruebas local creada antes de la migración 029. Con la base rehecha (`python datos/scripts/prepara_base_pruebas.py`) pasa.

### Qué revisan las pruebas unitarias
Respuestas en XML y JSON, cuerpos en ambos formatos, validaciones, tokens ausentes/inválidos/vencidos/revocados, roles sin permiso, Redis caído, la bitácora en cada escritura, que el contrato publicado sea el del repositorio y que el XML valide contra su XSD. Se usan PostgreSQL de pruebas y Redis simulado.

### Pruebas de integración (contra los contenedores reales)

| Prueba | Qué comprueba | Resultado |
|---|---|---|
| `test_compose_flujo` | El recorrido completo: sesión → escenario → intervenciones → aprobación → corrida → resultados, comparación y Pareto | 1 passed |
| `test_compose_cola` | Con 2 simuladores y 10 corridas, cada corrida se ejecuta **una sola vez** | 1 passed |
| `test_compose_redis` | Se apaga y prende Redis a mitad de la prueba: lo protegido responde 503 y todo se recupera solo | 1 passed |
| `test_compose_revocacion` | Tras cerrar sesión o reusar un refresh, el token se rechaza en **otro** servicio | 2 passed |
| `test_compose_roles_bd` | Cada rol de base de datos puede lo suyo y nada más; ninguno es superusuario | 14 passed |
| `test_compose_servicios` | Los 26: salud en XML y JSON, contrato correcto, ninguna consulta da error 5xx | 78 passed |
| `test_compose_xml` | Llamadas en XML entre servicios; XML inválido da 422 | 3 passed |

Las del grupo de las 14:00 (`microservicios/pruebas_integracion/`) corren auth, sesiones, usuarios y roles juntos: un cambio de rol o una baja cierran sesiones, el refresh y el logout valen en todos, y con Redis caído todos responden 503.

### Pruebas de seguridad contra los contenedores

| Caso | Esperado | Obtenido |
|---|---|---|
| Usuario autorizado lanza una corrida | 202, encolada | ✅ 202, se encola en Redis |
| Usuario sin permiso intenta aprobar | 403 | ✅ 403 PERMISO_INSUFICIENTE |
| Petición sin token | 401 | ✅ 401 TOKEN_AUSENTE |
| Token de servicio en una ruta de personas | 401 | ✅ 401 TOKEN_INVALIDO |
| Sesión cerrada, usada en otro servicio | 401 | ✅ Pasa |
| Redis caído | 503, nadie pasa | ✅ Pasa |

---

## Evidencias: peticiones reales del grupo de las 10:00

Se hicieron el 22/10/2026 contra el compose de pruebas (con su propia base y Redis). Cada fila es una petición real. **Cómo leer el código:** 2xx = bien · 401 = falta o falla el token · 403 = el rol no tiene permiso · 404 = no existe · 409 = conflicto con una regla · 415 = formato no aceptado · 422 = datos inválidos.

### casos
| Caso | Petición | Código | Resultado |
|---|---|---|---|
| Alta de un caso | POST /api/v1/cases | 201 | Caso de influenza en Monterrey registrado (id 3825) |
| Consulta en XML | GET /api/v1/cases/3825 | 200 | Mismo caso en XML (formato por defecto) |
| Consulta con filtros | GET /api/v1/cases | 200 | Lista de casos |
| Datos inválidos | POST /api/v1/cases | 422 | «La edad debe estar entre 0 y 120. El sexo no es un valor del catálogo.» |
| No existe | GET /api/v1/cases/99999999 | 404 | «No existe el caso.» |
| Sin token | GET /api/v1/cases | 401 | TOKEN_AUSENTE |
| Rol sin permiso | POST /api/v1/cases | 403 | PERMISO_INSUFICIENTE |
| Mismo caso dos veces | POST /api/v1/cases | 200 | **No se duplica:** regresa el existente |
| Fecha futura | POST /api/v1/cases | 422 | «La fecha de reporte no puede estar en el futuro.» |

### sincronizacion
| Caso | Petición | Código | Resultado |
|---|---|---|---|
| Lote de 2 casos | POST /api/v1/sync/cases | 200 | Uno se crea y otro se rechaza con su motivo |
| Mismo lote reenviado | POST /api/v1/sync/cases | 200 | Regresa lo guardado, **no duplica** |
| Consulta del lote | GET /api/v1/sync/batches/{id} | 200 | total 2, creados 1, rechazados 1, repetido: true |
| Datos inválidos | POST /api/v1/sync/cases | 422 | «batch_id debe ser un UUID válido.» |
| No existe | GET /api/v1/sync/batches/{id} | 404 | «No existe ese lote, o ya venció.» |
| Sin token / rol sin permiso | POST /api/v1/sync/cases | 401 / 403 | Rechazado |

### escenarios
| Caso | Petición | Código | Resultado |
|---|---|---|---|
| Crear | POST /api/v1/scenarios | 201 | id 6, borrador, versión 1 |
| Nueva versión | POST /api/v1/scenarios/6/versions | 201 | versión 2 |
| Historial | GET /api/v1/scenarios/6/versions | 200 | 2 versiones |
| Duplicar | POST /api/v1/scenarios/6/duplicate | 201 | id 7 |
| Datos inválidos | POST /api/v1/scenarios | 422 | «La duración en días debe estar entre 1 y 1,095.» |
| Nombre repetido | POST /api/v1/scenarios | 409 | «Ya tienes un escenario con ese nombre.» |
| No existe / sin token | — | 404 / 401 | Rechazado |

### intervenciones
| Caso | Petición | Código | Resultado |
|---|---|---|---|
| Agregar dos, mover, quitar, listar | POST/DELETE/GET …/versions/7/interventions | 201/200 | Funciona; quedan 2 |
| Encimadas del mismo tipo | POST …/interventions | 409 | «Ya hay una “Campaña de vacunación” del día 10 al 60 y esta se traslapa.» |
| Cobertura inválida | POST …/interventions | 422 | «La cobertura debe estar entre 0 y 1.» |
| Analista fija costo | PUT …/7/cost | 403 | Solo Epidemiólogo/Administrador |
| Costos de vacunación y cierre de escuelas | PUT …/cost | 200 | Guardados |

### validacion
| Caso | Petición | Código | Resultado |
|---|---|---|---|
| Validar versión | GET /api/v1/versions/7/validation | 200 | Contrasta con el motor; no guarda nada |
| Validar sin guardar | POST /api/v1/validate | 200 | Estratificado por edad; 8,392 personas sin edad se reparten |
| Intervención que termina antes de empezar | POST /api/v1/validate | 200 | `valido: false` con el motivo |
| Formato no aceptado | POST /api/v1/validate | 415 | Pide JSON o XML |

### aprobacion
| Caso | Petición | Código | Resultado |
|---|---|---|---|
| Enviar a revisión | POST /api/v1/scenarios/6/submit | 200 | Pasa a revisión y congela parámetros |
| Bandeja | GET /api/v1/reviews/pending | 200 | 1 pendiente |
| Analista intenta aprobar | POST …/6/review | 403 | Solo Epidemiólogo |
| Decisión inválida | POST …/6/review | 422 | «decision debe ser aprobar o rechazar.» |
| Enviar dos veces | POST …/6/submit | 409 | «Ya está en revisión.» |
| Aprobación | POST …/6/review | 200 | **aprobado**, versión 2 |

### escenarios-xml
| Caso | Petición | Código | Resultado |
|---|---|---|---|
| Exportar | GET /api/v1/scenarios/6/export | 200 | XML completo validado contra `escenario.xsd` |
| Importar | POST /api/v1/scenarios/import | 201 | Creado |
| XML que no cumple el esquema | POST …/import | 422 | Lista de errores del XSD |
| No es XML | POST …/import | 415 | Pide application/xml |
| XSD público | GET /api/v1/schemas/scenario.xsd | 200 | El esquema |

### corridas, simulador y resultados
| Caso | Petición | Código | Resultado |
|---|---|---|---|
| Lanzar | POST /api/v1/runs | 202 | Encolada al instante |
| Progreso | GET /api/v1/runs/14 | 200 | ejecutando, 10 % → luego **completado, 100 %** |
| Semilla inválida | POST /api/v1/runs | 422 | «seed debe ser un entero de 0 a 2147483647.» |
| Versión no aprobada | POST /api/v1/runs | 409 | «Solo se pueden ejecutar simulaciones sobre versiones aprobadas.» |
| Cancelar una terminada | POST /api/v1/runs/14/cancel | 409 | Solo se cancela una encolada |
| Estado del trabajador | GET /api/v1/worker/status | 200 | activo, 7 procesadas, 0 pendientes |
| Resultados antes de terminar | GET /api/v1/runs/14/results | 409 | Aún ejecutando |
| Resultados, curvas e indicadores | GET …/results, /curves, /indicators | 200 | Con aviso de que no es predicción |

### notificaciones, comparacion, pareto y estado-servicios
| Caso | Petición | Código | Resultado |
|---|---|---|---|
| Ver avisos / marcar leído | GET/POST /api/v1/notifications | 200 | Avisos de aprobación y simulación |
| Crear aviso con token de persona | POST /api/v1/notifications | 401 | Solo servicios |
| Comparar corridas | GET /api/v1/comparisons | 200 | Indicadores y series |
| Comparar una sola | GET /api/v1/comparisons | 422 | «Se necesitan al menos dos corridas distintas.» |
| Pareto (fallecimientos / casos) | GET /api/v1/pareto | 200 | Frontera calculada |
| Métrica inventada | GET /api/v1/pareto?metric=felicidad | 422 | Lista las métricas válidas |
| Salud de los 26 | GET /api/v1/services/health | 200 | ok: 26, degradado: 0, caído: 0 |
| Con «zonas» apagado | GET /api/v1/services/health | 200 | zonas sale **caído**, los demás ok |

Además, **9 capturas** de la consola muestran: el primer envío de un lote, su reenvío sin duplicar, una importación XML rechazada, una corrida lanzada y la misma corrida terminada.

### Grupo de las 14:00
La carpeta `evidencias/` del repositorio guarda la salida de las pruebas, la verificación de permisos y, por servicio, capturas de `/health` y de una respuesta en JSON y en XML.
