# AC-07 — Diagnóstico del mecanismo de observación

## Conclusión y alcance

Análisis local del 30/11/2026 sobre 865cfba26be517278be289370ae144f0e8d9c97d, rama main y árbol inicialmente limpio. Se revisaron el controlador y sus recibos, los ocho logs completos conservados, la extracción publicada y el servicio relevante. No se conectó con Salesforce ni con el navegador, ni se ejecutaron guardados, trazas, sesiones, cambios de configuración, despliegues o suites.

**Los artefactos existentes no permiten obtener un anclaje temporal común más preciso y fiable. No está acreditado un mecanismo capaz de demostrar la carrera bajo los criterios actuales.** Sí hay una mejora concreta de observación local que permitiría diagnosticar el envío; se propone únicamente su comprobación previa, sin ejecutar guardados ni prometer que resolverá el tiempo de servidor.

AC-07 sigue inconcluso aun si se mejorase el análisis temporal: una consulta inicial del guardado devolvió una fila. REVISION_DESACTUALIZADA no se reinterpreta como colisión de creación. Continúan abiertos AC-23, la parte jerárquica de AC-24, fase 4 y V1. Consumido **1 de 3 intentos totales**; quedan como máximo dos, sin reiniciar el contador.

## Envío: hechos e hipótesis

La barrera estaba en las rutas interceptadas de las dos peticiones Aura, después de que cada página emitiera su acción y antes de llamar a route.continue. Cada sobre tenía una acción guardarSemana y su revisión esperada "0". Se mantienen una acción por pestaña y cero reenvíos.

El segundo manejador que llegó a la barrera ejecutó Promise.all sobre las dos rutas. Cada callback invocó route.continue antes de suspenderse en su propio await; no existe un await de la primera respuesta que preceda a la invocación de la segunda. La promesa compartida released se resolvía después de ambas continuaciones, para liberar el manejador que había llegado primero. Esa espera no condicionaba el inicio de la segunda continuación al resultado de negocio de la primera. La operación que reanudó cada petición fue route.continue, no route.fetch, fetch ni una reproducción del sobre. La [API oficial de Route](https://playwright.dev/docs/api/class-route#route-continue) describe esa operación como envío de la petición interceptada a la red.

Las esperas secuenciales encontradas corresponden a preparación de lecturas y celdas, registro de rutas antes de los clics, y captura visual/lectura final después de esperar ambas respuestas. Los 600 ms de espera visual eran posteriores a los guardados. El proceso local esperaba una única llamada que ejecutaba todo el controlador, no una llamada por cada guardado.

Los recibos sitúan la captura de la pestaña 2 veintiún milisegundos antes que la pestaña 1; se invocó primero route.continue para la pestaña 2 según el orden de iteración. No se registró una marca por invocación ni por resolución de route.continue, ni los tiempos de transporte. El campo releasedTogether acredita la estructura del código, no igualdad de instantes físicos de transmisión.

La observación de respuesta decodificada ocurrió a 923 ms de la barrera para la pestaña 2 y a 1.550 ms para la pestaña 1. Esos valores incluyen espera local, descarga, decodificación JSON y consulta de cabeceras; no son instantes de recepción de primer byte, duraciones de servidor ni prueba de serialización. El reloj del cliente no se iguala al del servidor.

**Hipótesis pendientes:** cola en transporte, conexión, sesión, procesamiento de plataforma u otra espera no observada. El controlador no demuestra cuál intervino. Tampoco la consulta con una fila identifica por sí sola la capa responsable. No se atribuye la causa al navegador, Lightning o Salesforce.

El servicio consulta/bloquea la cabecera antes de bloquear proyectos y antes de insertar. El log perdedor encuentra una fila, relee revisión y sale por conflicto sin entrar en bloquearProyectos ni producir DML_BEGIN. Por tanto, el bloqueo explícito del proyecto en ese guardado no explica una espera previa a su consulta de cabecera. Esto no descarta otros bloqueos internos no observados ni prueba que no hubiera esperas.

## Integridad y extracción de logs

Se leyeron 238.756 bytes en ocho logs: cada tamaño coincide con LogLength. En ambos guardados coinciden las huellas publicadas, identidad de A, método y RequestIdentifier, que reproduce exactamente el identificador HTTP con el prefijo TID:. Se verificaron los 16 eventos seleccionados en el JSON original; ninguno está alterado o ausente del log completo.

No se encontraron marcadores de truncamiento, falta de EXECUTION_FINISHED o retrocesos del contador relativo. Son indicios consistentes de integridad de los archivos recibidos, no una garantía universal de que la plataforma registre cada evento interno.

La selección pública omitía intencionadamente otras categorías; no era una transcripción completa. En particular, no incluía los siguientes eventos de savepoint:

| Log / pestaña | Evento | Línea del archivo | Prefijo local | Contador relativo, ns |
|---|---|---:|---|---:|
| 07Lg700000FA8IDEA1 / 2 | SAVEPOINT_SET | 403 | 17:34:28.2 | 46480604 |
| 07Lg700000FA8IDEA1 / 2 | SAVEPOINT_RELEASE | 1040 | 17:34:28.470 | 470393067 |
| 07Lg700000F9lIQEAZ / 1 | SAVEPOINT_SET | 403 | 17:34:29.1 | 48593827 |
| 07Lg700000F9lIQEAZ / 1 | SAVEPOINT_RELEASE | 570 | 17:34:29.106 | 106972940 |

No se omitieron de aquella selección consultas iniciales de cabecera ni DML_BEGIN/DML_END. La ganadora devuelve cero filas y ejecuta inserción de cabecera, inserción de detalle y actualización de revisión. La perdedora devuelve una fila, lanza la excepción de revisión y revierte su savepoint, sin esas escrituras. La [evidencia del diagnóstico](evidencias/AC-07-DIAGNOSTICO.json) añade el contraste sin reemplazar [AC-07.json](evidencias/AC-07.json).

## Precisión temporal: rectificación delimitada

La descripción inicial de prefijos era incompleta: no hay un único prefijo en cada log. SAVEPOINT_RELEASE utiliza .470 y .106 respectivamente; los eventos siguientes vuelven a .2 y .1, incluso EXECUTION_FINISHED, aunque sus contadores relativos siguen creciendo. Otra lectura conservada cambia de 17:31:33.1 a 17:31:34.209. No debe suponerse que cada prefijo refleja un reloj actualizado de la misma manera en todas las categorías.

La documentación oficial define el prefijo como hora del evento en la zona del usuario, con milisegundos, y el valor entre paréntesis como nanosegundos desde el inicio de esa petición. Esa definición nominal no explica ni calibra las discrepancias observadas aquí. [Debug Log](https://developer.salesforce.com/docs/platform/apex-dev/references/apex-dev/apex-debugging-debug-log.html).

StartTime aparece con fracción .000 en los ocho recibos. Eso es una observación de esta muestra, **no demuestra que el campo tenga siempre resolución de un segundo**. DurationMilliseconds expresa duración y RequestIdentifier correlaciona la petición; la documentación de [ApexLog](https://developer.salesforce.com/docs/platform/object-reference/references/standard-objects/object-apexlog.html) no aporta una cota de error o sincronización entre estos orígenes.

La anterior frase «incertidumbre mínima de un segundo» debe entenderse como cautela adoptada en aquel análisis, no como una cota medida o garantizada. No hay base para asignar ahora un margen numérico más preciso. Los prefijos adicionales no resuelven el origen absoluto del contador: en estos ejemplos coinciden con la parte milisegundo del contador transcurrido, observación compatible con varias implementaciones, no una calibración independiente. No se suman contadores de peticiones distintas ni se construye un intervalo común con precisión ficticia.

Los recibos conservaron nombres de cabeceras y valores de correlación, no un registro temporal completo de red; no hay Server-Timing en los nombres recogidos. No se pueden reconstruir retroactivamente los tiempos no capturados. La duración de ApexLog tampoco coincide exactamente con EXECUTION_FINISHED menos EXECUTION_STARTED, de modo que no se asumen idénticos límites de medición.

## Única continuación propuesta: observador pasivo con prueba previa de lectura

**Viabilidad parcial:** útil para delimitar el envío local; insuficiente por sí solo para acreditar la carrera del servidor. No se propone otro guardado con el mismo dispositivo de observación ni un cambio de aceptación.

1. Añadir exclusivamente al controlador local marcas monotónicas antes/después de cada invocación y resolución de route.continue, captura de respuesta y requestfinished, con el origen de reloj declarado. Conservar la barrera y las peticiones originales, sin reconstruir ni reenviar sobres. Registrar request.timing al terminar cada petición, sus identificadores, y solo los campos de transporte necesarios; sin cookies, sesiones ni cabeceras de autenticación. La [API de Request](https://playwright.dev/docs/api/class-request#request-timing) distingue tiempos de petición, primer byte y final; son tiempos del cliente y pueden no estar disponibles.
2. Verificar disponibilidad y correspondencia unívoca con **un par de lecturas leerSemana**, una por pestaña de A, de una semana ausente comprobada en el inventario autorizado. No editar celdas ni enviar guardarSemana. Correlacionar cada lectura con su log y comprobar la cobertura de las marcas. Este par permitiría detectar una espera en la invocación/reanudación local, o acotar la región que sigue sin observarse. No probaría una carrera de escritura ni sustituiría su criterio.
3. Evaluar dos condiciones separadas: que las nuevas marcas diagnostiquen realmente el transporte, y que exista un anclaje común de servidor con precisión y error justificados. Solapar ventanas HTTP, obtener valores subsegundo de request.timing o ver ambos route.continue pendientes no satisface la segunda. Si solo se dispone del patrón de logs actual, detenerse sin guardados: la propuesta habrá aclarado el transporte, pero no habilitado una repetición útil de AC-07.
4. Solo un alcance posterior que resuelva esa segunda condición podría usar los **dos intentos restantes**, con semanas distintas de las ya conservadas. Éxito: solapamiento superior a la incertidumbre, dos consultas iniciales vacías anteriores a la inserción ganadora, un éxito y CONFLICTO_CREACION/CONTENCION, una cabecera revisión 1, una línea de 15 o 30 minutos, perdedor sin efectos ni reenvío y borrador conservado. Una fila inicial, tiempo ambiguo o solo ventanas HTTP solapadas seguirían siendo inconclusos; otro error exigiría diagnóstico.

La precomprobación requeriría acceso legítimo a A en dos pestañas, observación local y trazas propias acotadas. Si fuera imprescindible Login As, necesitaría una autorización específica nueva; la excepción anterior está cerrada. También requeriría contrastar el destino compartido antes de operar y restaurar acceso y auxiliares al terminar. Este diagnóstico no ejecuta ni autoriza tales operaciones, ni añade permisos funcionales, usuarios, endpoints, esperas Apex o consumo artificial de CPU.

No se identifica con los artefactos disponibles una mejora local que garantice el anclaje de servidor exigido. La propuesta queda limitada a una comprobación de utilidad; no es un procedimiento de carrera ya validado. Cualquier método alternativo de aceptación tendría que justificarse por separado y no se introduce aquí.

## Conservación y revisión

Línea base documentada, no consultada de nuevo: tres proyectos, cinco cabeceras, seis líneas activas y tres eliminadas. Permanecen como referencias SEM-000004/DED-000008 del 02/11, revisión 1 y 30 minutos, y SEM-000003/DED-000007 del 09/11, revisión 1 y 15 minutos. Este bloque no realizó operaciones remotas que pudieran alterar esos registros, el histórico o P06.

Se preservan los 25 archivos privados de entrada identificados mediante huellas, el JSON original de AC-07 y sus resultados. El informe original recibe una nota de precisión posterior; la nueva evidencia se guarda separadamente. La revisión editorial y de enlaces se limita a los documentos afectados. No se repiten inventarios, restauraciones o pruebas generales ya acreditadas.
