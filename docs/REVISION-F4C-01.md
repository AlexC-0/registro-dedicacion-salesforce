# Revisión F4C-01 — Contador y aceptación pendiente

Fecha: 30/11/2026. Base c454daa9418f69e4e46b47546ea9d98a4ea43709, main, remoto AlexC-0/registro-dedicacion-salesforce y árbol inicialmente limpio. Corrección completada; fase 4 y V1 abiertas.

## Cambio de presentación

p07InformeDedicacion selecciona «línea» solo cuando numeroLineas es 1; muestra «líneas» para cero o múltiples. Un getter deriva la etiqueta del resultado existente y el HTML la interpola. Cantidad, minutos, contrato, filtros, controles y estructura accesible se conservan. No se modifican Apex, modelo, guardado o dependencias.

Se amplían aserciones dentro de dos casos Jest existentes: tres líneas/105 minutos, una línea/60 y cero líneas/0. No se añade una batería ni casos nuevos. Las dos suites existentes de la consulta pasan **35/35 pruebas**. Ejecución reproducible:

~~~powershell
node node_modules/@salesforce/sfdx-lwc-jest/bin/sfdx-lwc-jest -- --runInBand --testPathPattern=p07InformeDedicacion
~~~

Son comprobaciones DOM con Apex y componentes base simulados. No se repiten las 57 pruebas de la cuadrícula ni Apex porque el ajuste no afecta a esos componentes. Las 92 Jest y 26 Apex de 4B conservan su fecha y alcance históricos.

## Instalación acotada y contraste

Se verificaron organización y cuenta técnica contra el registro privado: p06-renovaciones-dev, Developer Edition compartida con P06, API 65.0. La recuperación inicial de los cinco archivos del bundle coincidió con la base publicada.

| Operación | Identificador | Resultado final |
|---|---|---|
| Recuperación previa | 09Sg700000cYvVqEAK | Succeeded, cinco archivos iguales a la base |
| Validación sin persistencia | 0Afg700000LqmdxCAB | Succeeded, done=true, success=true, checkOnly=true, 1/1 |
| Despliegue | 0Afg700000LqmpFCAR | Succeeded, done=true, success=true, checkOnly=false, 1/1 |
| Recuperación posterior | 09Sg700000cZVavEAG | Succeeded, cinco archivos coincidentes con las fuentes corregidas |

[revision-f4c-01.xml](../manifest/revision-f4c-01.xml) contiene exclusivamente LightningComponentBundle:p07InformeDedicacion, API 65.0. Validación y despliegue usan NoTestRun; cero pruebas Apex nuevas y cero errores de componentes. Se mantuvieron las seis huellas de cinco archivos desplegables y manifiesto entre validación, despliegue y contraste final.

El contraste normaliza solo CRLF/LF y salto final. No requiere normalizaciones semánticas XML ni acepta diferencias de aplicación. Los ensayos Jest no forman parte del paquete remoto. No se abrió una nueva sesión funcional ni se repitió el recorrido de 4C: el singular está demostrado localmente y sus fuentes instaladas están contrastadas, sin atribuir una nueva observación visual en Salesforce.

## Conservación

Inventarios antes/después sin diferencias: tres proyectos, tres cabeceras, cuatro líneas activas y tres eliminadas; campos accesibles inventariados, SystemModstamp y revisiones conservados. Se mantienen nueve asignaciones explícitas, perfiles, usuarios, grupos, pertenencias, informes y carpetas; cero asignaciones de P07_InformesLectura. Login As=false y RunReports=false; SecuritySettings idéntico. No hubo cambio de configuración temporal.

P06 conserva los 432 registros y cuatro comparticiones manuales; también usuarios, grupos, pertenencias, permisos, metadatos e inventario Apex comprendidos en el contraste. La lectura técnica no amplió FLS: el inventario conserva el límite anterior de campos disponibles a esa identidad, complementado por metadatos y SystemModstamp. No se ejecutaron pruebas P06.

Capacidad observada de nuevo: Salesforce 4/4, Platform 3/6; las tres identidades P07 están activas, usan Platform y carecen de rol. No existen roles P07_. No se crearon usuarios ni se reservaron licencias.

## Aceptación y siguiente bloque

[ACEPTACION.md](ACEPTACION.md) consolida los 25 criterios, sus resultados exigidos, evidencia, parte demostrada y pendiente por nivel. Permanecen AC-07, AC-22, AC-23 y la parte jerárquica de AC-24. Las variantes relacionadas de AC-11/14/21 remiten a ellos, sin ensayos duplicados.

La consulta y las denegaciones de informes pendientes en documentos históricos ya tienen evidencia real en 4C. El requisito acordado de teclado, etiquetas y errores tiene evidencia básica real en 4 y 4C; lector de pantalla y auditoría completa siguen sin probarse, sin convertirse en una exigencia de certificación.

[ENSAYOS-PENDIENTES.md](ENSAYOS-PENDIENTES.md) concreta datos, acceso, secuencia, evidencia, límites de intentos, conservación y restauración. El primer [bloque AC-22](BLOQUE-AC22.md) utiliza una celda y una respuesta retenida después de confirmación independiente. Su ejecución está pendiente: primero debe comprobarse soporte de interceptación con una lectura inocua. No se ha probado esa capacidad del controlador conectado ni se ha reactivado Login As.

Para AC-07/23 se exige solapamiento acreditado en servidor, no clics próximos o revisiones antiguas. AC-24 prevé A/B en una rama temporal exclusiva P07, con revisión previa de reglas y restauración; no presume un usuario o licencia adicional. Las necesidades de autorización están agrupadas, sin ejecutar ensayos durante esta entrega.

## Revisión y evidencias

Revisión editorial de 120 archivos propios versionados y cinco entregables nuevos (125 en total), incluyendo instrucciones, código, metadatos y documentación: redacción técnica neutral, identificadores y atribuciones legales conservados. No se modifica el historial ni se revisan publicaciones remotas anteriores. Los documentos y JSON de 4C y de las fases previas se conservan como antecedentes; la vista vigente distingue sus pendientes ya resueltos.

[Evidencia de esta revisión](evidencias/REVISION-F4C-01.json): resultados finales, huellas, conservación y capacidad observada. Los recibos completos y auxiliares de ejecución permanecen privados. Los nuevos procedimientos son preparación, no resultados de ensayos.

## Archivos afectados

- Presentación y comprobación existente: [p07InformeDedicacion.js](../force-app/main/default/lwc/p07InformeDedicacion/p07InformeDedicacion.js), [HTML](../force-app/main/default/lwc/p07InformeDedicacion/p07InformeDedicacion.html) y [pruebas](../force-app/main/default/lwc/p07InformeDedicacion/__tests__/p07InformeDedicacion.test.js).
- Selección remota: [revision-f4c-01.xml](../manifest/revision-f4c-01.xml).
- Estado y contexto: [AGENTS.md](../AGENTS.md), [README.md](../README.md), [STATUS.md](STATUS.md), [ENVIRONMENT.md](ENVIRONMENT.md), [PROJECT_BRIEF.md](PROJECT_BRIEF.md) y [ARQUITECTURA.md](ARQUITECTURA.md).
- Aceptación y ejecución futura: [ACEPTACION.md](ACEPTACION.md), [ENSAYOS-PENDIENTES.md](ENSAYOS-PENDIENTES.md) y [BLOQUE-AC22.md](BLOQUE-AC22.md).
- Resultado: este documento y [REVISION-F4C-01.json](evidencias/REVISION-F4C-01.json).

Quince archivos modificados o nuevos; diez archivos históricos de evidencias y fases 4B/4C comprobados byte a byte, sin diferencias. JSON y XML legibles, enlaces locales existentes, 25 filas vigentes y git diff --check satisfactorio. La revisión no abarca publicaciones remotas anteriores ni reescribe su contenido.
