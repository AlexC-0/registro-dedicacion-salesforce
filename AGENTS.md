# P07 — Registro semanal de dedicación

## Estado vigente — V1 cerrada con excepciones de validación

Aceptación del 30/11/2026 sobre la referencia revisada 4ce2c9e87fe85c6bdb49d1306a9879b82c9422af como proyecto de demostración. AC-07 y AC-23 conservan su evidencia concurrente pendiente, aceptada como excepción para este cierre; no se consideran superados ni se declara aptitud productiva. Decisión y continuidad en [ENTREGA-V1.md](docs/ENTREGA-V1.md), resultados técnicos en [ACEPTACION.md](docs/ACEPTACION.md).

El alcance vigente es exclusivamente documental. No acceder a Salesforce, ejecutar suites o demostraciones, desplegar ni modificar código, metadatos, datos, permisos o configuración. No ejecutar staging, commits, push, etiquetas, releases ni operaciones equivalentes. Las autorizaciones de fases anteriores son antecedentes cerrados; no habilitan nuevas actuaciones. La evolución requiere un nuevo alcance explícito.

Se conservan datos, papelera, revisiones y evidencias históricas, incluido VALIDACION-FINAL.json con el estado de aceptación anterior. El último inventario y la restauración constan en el antecedente siguiente; no se han vuelto a comprobar remotamente para este cierre. Prevalece este estado sobre las indicaciones históricas de aceptación abierta.

## Antecedente — validación final y entrega revisable

El 30/11/2026, sobre ebe9a62d8342f797fd249fb22dff5777632f2a05, se completó AC-24 con B como superior temporal de A: cabecera y detalle de A denegados por URL, controles propios de B visibles y consulta de 60 minutos; A conservó acceso. UserRecordAccess y comparticiones concordantes. Los roles originales están restaurados y los dos roles temporales retirados.

El observador local ampliado ejecutó un par de lecturas inocuas, con tiempos de transporte y correlación exacta, pero no obtuvo anclaje temporal común suficiente. AC-07 sigue inconcluso: un intento total de tres, cero nuevos y máximo dos restantes. AC-23 queda bloqueado antes de crear fixtures: cero intentos de tres. No atribuir el cruce HTTP a concurrencia Apex ni reiniciar contadores.

Dieciocho fuentes recuperadas coincidentes y paquete convertido localmente. Sin defectos nuevos de producto, cambios funcionales, despliegues o nuevas suites Jest/Apex. Cero registros de negocio nuevos; se conservan tres proyectos, cinco cabeceras, seis líneas activas, tres eliminadas y todo el histórico. P06 conserva 432 registros y cuatro comparticiones manuales sin diferencias. Nueve asignaciones P07, RunReports=false e informe sin cambios.

Roles, grupos, pertenencias, SecuritySettings y diagnóstico previo restaurados; Login As=false, sesión técnica verificada e interceptores/sesiones delegadas retirados. Excepciones temporales cerradas. La entrega, instalación, demostración y material de presentación están preparados para revisión; fase 4 y V1 siguen abiertas por AC-07/23. Véanse [ENTREGA-V1.md](docs/ENTREGA-V1.md), [evidencia final](docs/evidencias/VALIDACION-FINAL.json) y [ACEPTACION.md](docs/ACEPTACION.md).

## Antecedente — primer intento AC-07 inconcluso

El 30/11/2026, sobre 3c96fc2f49538b2ece5e94f570df9499988e79cc, se ejecutó un intento con dos pestañas reales de A para el 02/11: un guardado por pestaña, 15 y 30 minutos en proyectos distintos. La pestaña 2 confirmó revisión "1" y 30 minutos; la pestaña 1 encontró una cabecera, recibió REVISION_DESACTUALIZADA y conservó texto/borrador sin reenvío. No se acreditan las dos consultas vacías ni el solapamiento requerido. Parada tras un intento por falta de evidencia temporal fiable; sin defecto observado de producto.

Se conservan SEM-000004 y DED-000008: cinco cabeceras, seis líneas activas, tres eliminadas y tres proyectos. Histórico P07, incluidas las semanas del 09, 16 y 23/11, y P06 sin diferencias. Nueve asignaciones y RunReports=false conservados. Interceptores retirados, sesión delegada cerrada, Login As=false, SecuritySettings original y sesión técnica verificada. Traza y nivel propios retirados; diagnóstico anterior intacto. La excepción temporal queda cerrada y no habilita una repetición.

Once fuentes instaladas coincidentes; sin cambios de producto, despliegues ni nuevas pruebas Jest/Apex. AC-22 sigue demostrado; AC-07, AC-23 y la parte jerárquica de AC-24 siguen abiertos, al igual que fase 4 y V1. Véanse [AC-07.md](docs/AC-07.md), [evidencia](docs/evidencias/AC-07.json) y [matriz](docs/ACEPTACION.md).

### Diagnóstico local posterior

Sobre 865cfba26be517278be289370ae144f0e8d9c97d se contrastaron controlador, recibos y ocho logs existentes, sin operaciones remotas. No se encontró una espera del primer resultado antes de invocar la segunda continuación; la causa de la diferencia de ejecución sigue sin determinarse. Se precisan prefijos omitidos y el carácter no calibrado de la incertidumbre anterior. No hay anclaje común fiable ni carrera acreditada. La única propuesta es comprobar un observador local mejorado mediante lecturas, sin guardados; no se ejecutó y no garantiza resolver el tiempo de servidor. Consumido un intento de tres, quedan como máximo dos. Véase el [diagnóstico](docs/AC-07-DIAGNOSTICO.md). Las excepciones temporales siguen cerradas.

## Antecedente — AC-22 demostrado

El 30/11/2026, sobre 81e91ce43674a947cef25ec72753ca22bc394497, se ejecutó un único guardado como A para la semana del 09/11: 0,25 h, revisión "1", 15 minutos. Una lectura independiente confirmó la persistencia mientras la respuesta estaba retenida. Tras impedir su entrega, la interfaz conservó texto/borrador, mostró incertidumbre y bloqueó Guardar. Comparación 0/15/15 y adopción con confirmación, sin segundo guardado.

Se conservan SEM-000003 y DED-000007: cuatro cabeceras y cinco líneas activas en total, además de tres eliminadas y tres proyectos. Los registros históricos, permisos y P06 no presentan diferencias en el inventario. Interceptores retirados, sesión A cerrada, Login As=false, SecuritySettings original y sesión técnica recuperada/verificada. Excepción temporal cerrada; no reactivarla ni repetir el ensayo por continuidad.

Once fuentes instaladas contrastadas; sin cambios de producto, despliegues, Jest, Apex o trazas nuevos. Quedan AC-07, AC-23 y parte jerárquica de AC-24; fase 4 y V1 abiertas. Véanse docs/AC-22.md, docs/evidencias/AC-22.json y docs/ACEPTACION.md. Los procedimientos anteriores son preparación histórica, no autorización para otros bloques.

## Antecedente — corrección F4C-01 y aceptación

El 30/11/2026, sobre c454daa9418f69e4e46b47546ea9d98a4ea43709, se corrigió únicamente la etiqueta singular/plural de p07InformeDedicacion. Comprobados 0/1/3 en casos existentes; 35/35 Jest de la consulta. Validación 0Afg700000LqmdxCAB y despliegue 0Afg700000LqmpFCAR: Succeeded, 1/1 bundle, NoTestRun. Recuperación 09Sg700000cZVavEAG: cinco archivos coincidentes, mismas huellas aceptadas.

Login As=false, RunReports=false, nueve asignaciones y datos P07/P06 conservados. Sin nuevas sesiones funcionales ni pruebas Apex. La matriz AC-01 a AC-25 está consolidada: pendientes reales AC-07, AC-22, AC-23 y parte jerárquica de AC-24. Teclado básico acreditado; lector de pantalla y auditoría completa no ejecutados, sin añadir requisitos de certificación.

Los procedimientos de concurrencia, respuesta perdida y jerarquía están preparados, no ejecutados. Las autorizaciones temporales anteriores permanecen cerradas. No activar accesos, roles, trazas ni crear fixtures por continuidad. Fase 4 y V1 abiertas. Véanse docs/REVISION-F4C-01.md, docs/ACEPTACION.md, docs/ENSAYOS-PENDIENTES.md y docs/BLOQUE-AC22.md.

## Antecedente: recorrido funcional de fase 4C

Sobre 24f84c942ee178d3aa87a8489687be157c125a0d se comprobó la consulta en sesiones reales: A y coordinación obtienen tres líneas de A y 105 minutos; B una línea propia y 60. Histórico inactivo, semana vacía, intervalo, filtros inválidos, recuperación y teclado básico a 800 × 700 comprobados. Los nueve intentos de los tres informes estándar conocidos terminan sin ejecución ni datos, con error de acceso al objeto Report.

Login As está restaurado a false, SecuritySettings coincide con el estado previo y la sesión técnica está recuperada y verificada. La excepción temporal de fase 4C queda cerrada. No reactivarla ni repetir recorridos por continuidad. Se conservan nueve asignaciones explícitas, RunReports=false, datos, revisiones, papelera y P06. Sin despliegues ni nuevas ejecuciones Jest/Apex. La pluralización «1 líneas» queda como incidencia menor pendiente; no iniciar correcciones o ensayos adicionales sin nuevo alcance. Fase 4 y V1 abiertas, con los demás criterios intactos. Véanse docs/FASE-4C.md y docs/evidencias/FASE-4C.json.

## Contexto

Proyecto independiente de demostración con datos ficticios. Consultar README.md, docs/PROJECT_BRIEF.md, docs/STATUS.md y docs/ENVIRONMENT.md antes de trabajar; consultar docs/MODELO_DATOS.md y docs/ACCESO.md antes de modificar modelo o permisos.

Conservar cambios existentes y comprobar raíz, rama, remotos y estado Git antes de editar. No utilizar repositorios, datos ni configuraciones de otros proyectos como material de implementación. Como antecedente, la fase 3B utilizó la Developer Edition compartida con P06, alias p06-renovaciones-dev, y habilitó tres identidades ficticias P07, permisos, grupos, página, catálogo y recorridos funcionales. Esa autorización está cerrada. Conservar el contrato, los componentes, registros, permisos y asignaciones existentes; no reinstalar fases anteriores.

## Antecedente: estado de fase 1B

Instalación técnica completada en el destino compartido: esquema contrastado, jerarquía de proyecto y semana desactivada y verificada, grupos vacíos, permisos sin asignar y cero registros P07. Conservar los resultados y errores de docs/evidencias/FASE-1B.json. Los criterios funcionales, el servicio Apex y la cuadrícula LWC siguen pendientes; no repetir la instalación ni iniciar nuevas fases por inercia.

## Antecedente: resultado y alcance de fase 2A

Implementar lectura y guardado propios con autorización, claves canónicas, revisión, bloqueo y rollback. Proteger DML directo y operaciones alternativas mediante controles de dominio. Validar y desplegar un manifiesto P07 acotado con pruebas Apex SeeAllData=false y destino explícito. No ejecutar la batería P06 ni crear usuarios o datos funcionales persistentes. Mantener pendientes interfaz LWC, informe, sesiones ordinarias y concurrencia real no demostrada.

Fase 2A completada: validación 0Afg700000L9ei5CAB y despliegue 0Afg700000L9H7ECAV satisfactorios; 18 pruebas aisladas, servicio 276/282 líneas y triggers 100 %. Doce archivos recuperados y contrastados. Conservar los errores previos y la evidencia de docs/evidencias/FASE-2A.json. Grupos vacíos, cuatro permisos sin asignar y cero registros P07; P06 sin diferencias en el inventario acotado. No iniciar LWC, sesiones ordinarias o nuevos ensayos por inercia.

## Antecedente: resultado y alcance de fase 3A

Implementar el cliente sobre las llamadas imperativas existentes. Conservar revisión como texto, guardado único, borrador ante errores y decisiones explícitas ante conflictos o incertidumbre. Verificar respuestas fuera de orden y límites del conjunto. No crear datos o identidades funcionales persistentes, asignar permisos, activar páginas globales ni ejecutar pruebas P06. Documentar por separado mocks, validación remota y límites de demostración real.

Fase 3A completada: p07DedicacionSemanal, 48 pruebas Jest, validación 0Afg700000L9eF4CAJ y despliegue 0Afg700000L94MtCAJ satisfactorios con 18 pruebas Apex P07. Cinco archivos recuperados y contrastados. Conservar la versión previa, corrección y evidencias de docs/evidencias/FASE-3A.json. Sin datos persistentes, asignaciones ni páginas activadas; P06 conservado en el inventario acotado. Sesiones funcionales, informe y concurrencia real requieren la siguiente fase autorizada.

## Antecedente: alcance de fase 3B

Miembro A dentro del ámbito, miembro B fuera y coordinación con lectura de A. Utilizar licencias disponibles y perfil propio si resulta necesario; no modificar perfiles compartidos ni políticas globales. No enviar correos, invitaciones o restablecimientos. Las dedicaciones se crean mediante el flujo autorizado, sin claves manuales. Registrar sesiones efectivas, persistencia, pantalla desactualizada, denegaciones y retirada/restauración del ámbito; distinguirlas de pruebas aisladas. Conservar todos los datos y evidencias, sin cerrar V1 ni iniciar el informe.

## Desarrollo

Mantener minutos enteros, semanas de lunes a domingo, unicidad canónica, límite diario agregado, guardado atómico y control de revisión. Las invariantes deben estar protegidas en servidor en todas las rutas de escritura expuestas. No confiar en usuario, propietario, claves, revisiones nuevas o permisos suministrados por el cliente.

La coordinación consulta dentro de su ámbito y no edita dedicación ajena. No sustituir comprobaciones por función con pruebas de administrador. Preservar el borrador ante validaciones, errores y conflictos.

No añadir Flow, Batch Apex, integraciones, programación ni dependencias sin una necesidad funcional concreta. No utilizar producción ni datos reales.

## Entorno y comprobaciones

Toda operación remota debe utilizar un destino expresamente identificado para P07 y especificarlo en el comando. Un alias por sí solo no acredita la identidad de una organización. El destino compartido debe contrastarse con el registro privado antes de escribir. Se utiliza la autenticación de la cuenta técnica existente; no reutilizar identidades funcionales ni modificar sus asignaciones. No modificar herramientas globales.

Distinguir revisión estática, conversión local, compilación en Salesforce, despliegue, pruebas Apex, pruebas LWC y comprobación funcional. Registrar resultados realmente obtenidos y conservar fallos relevantes sin presentarlos como éxitos. No publicar secretos, tokens, archivos de autenticación ni enlaces reutilizables de acceso.

## Documentación

Castellano técnico, directo y neutral. Documentar comportamiento, decisiones, comprobaciones y limitaciones. No incluir relatos de conversaciones, atribuciones de elaboración, autorreferencias, firmas ni coautorías automáticas. Conservar licencias y créditos legales de terceros. No copiar encargos operativos al repositorio.

Los títulos de commit propuestos siguen el formato `tipo: descripción`, sin ámbitos entre paréntesis.

## Antecedente: resultado de fase 3B

Aplicación y navegación P07 habilitadas, tres identidades funcionales y catálogo ficticio conservados. Validación final 0Afg700000LAPh1CAH y despliegue 0Afg700000L9NhGCAV: 13/13 componentes, NoTestRun; Apex y LWC sin cambios. Guardado propio, revisión antigua, denegaciones y retirada/restauración del ámbito comprobados en sesiones reales. Conservar tres proyectos, tres semanas, cuatro líneas activas y tres eliminadas en papelera; detalles y límites en docs/STATUS.md y docs/evidencias/FASE-3B.json.

Login As restaurado a false, sesión técnica recuperada y permisos temporales de catálogo retirados. No reactivar accesos temporales, repetir ensayos o modificar datos por inercia. P06 conserva 432 registros y cuatro comparticiones manuales en el contraste acotado. V1 abierta; accesibilidad parcial, informe y otros escenarios pendientes no constituyen una autorización automática para ejecutarlos.

## Antecedente: resultado de fase 4

Informe instalado sobre 00d731463fca5567a4ea01cbaebb23895c1e5d11: validación 0Afg700000LHNsACAX y despliegue 0Afg700000LHgI5CAL satisfactorios, cuatro componentes. Continuación del 25/11/2026 sobre 2a647640858f80a8b3c701ecbfb37c6867def0a8.

Sesiones reales: A obtiene tres líneas y 105 minutos, B una y 60, coordinación tres de A y 105 sin B. A concilia cuadrícula 1,75 h y cabecera 105/revisión 5; B, 1 h y cabecera 60/revisión 2. Coordinación consulta la cabecera de A con 105/revisión 5 y recibe denegación al editarla. Su cuadrícula propia muestra 0 h y no representa la dedicación de A.

Se corrigió la pérdida del cero inicial al escribir un decimal en una celda vacía: el LWC conserva el texto en edición separado del borrador significativo. La regresión nueva falló antes de corregir; después, 49/49 pruebas Jest en dos suites satisfactorias. Validación 0Afg700000LIaTyCAL y despliegue 0Afg700000LIPVKCA5: Succeeded, un bundle, NoTestRun. Recuperación 09Sg700000bjuwnEAA: cinco archivos coincidentes. Sin cambios de Apex o modelo ni pruebas Apex nuevas.

Las tres asignaciones de P07_InformesLectura se retiraron tras comprobar acceso a un informe público ajeno. Permanecen las seis asignaciones explícitas anteriores y RunReports=false en los conjuntos efectivos, incluido el perfil, de A, B y coordinación. El informe, la carpeta y la pestaña permanecen instalados; su ejecución funcional queda deshabilitada. No se modificaron carpetas de otros proyectos.

P07 conserva tres proyectos, tres semanas, cuatro líneas activas y tres eliminadas, incluidos campos inventariados y SystemModstamp. P06 conserva 432 registros, cuatro comparticiones manuales, grupos, pertenencias, asignaciones, usuarios preexistentes, objetos y permisos del inventario; también su carpeta, informe y nueve entradas no P07 del inventario Apex. Login As se utilizó temporalmente para las tres identidades y se restauró a false; SecuritySettings coincide con la referencia inicial y la sesión técnica está recuperada. No se crearon usuarios, contraseñas ni dedicaciones. Licencias: Salesforce 4/4 y Salesforce Platform 3/6.

La excepción temporal de Login As está cerrada. No reasignar RunReports, reactivar accesos temporales o alterar carpetas ajenas por continuidad. Las pruebas del informe anteriores a la retirada no representan capacidad disponible al terminar. La fase y V1 siguen abiertas: falta resolver una habilitación compatible con el aislamiento requerido. Mantener los límites de accesibilidad completa, concurrencia, resultado desconocido y jerarquía. No ejecutar staging, commits ni push. Véanse docs/STATUS.md y docs/evidencias/FASE-4.json.

## Antecedente: revisión de actualización fallida

Sobre 9f259d665671814964ef9a762f4a4c83c28284e8 se corrigió la limpieza del texto en edición al aceptar descarte para actualizar o cambiar de semana. Cuatro regresiones fallidas antes; 57/57 Jest después, con cancelación y escritura decimal conservadas. Validación 0Afg700000LIvmvCAD y despliegue 0Afg700000LIQcgCAH finalizados, un bundle, NoTestRun; recuperación 09Sg700000bkRuMEAU, cinco archivos coincidentes.

No hubo recorrido funcional nuevo ni reactivación de Login As. Datos, revisiones, papelera, informe sin habilitación, seis asignaciones previas y P06 conservados. Mantener fase 4 y V1 abiertas y las evidencias anteriores. Véase docs/evidencias/FASE-4-ACTUALIZACION-FALLIDA.json.

## Antecedente: resultado de fase 4B

Consulta P07_InformeService y p07InformeDedicacion instalada: validación 0Afg700000LJDjpCAH y despliegue 0Afg700000LJEUbCAP, 7/7 componentes y 26/26 pruebas Apex en ambos; 92/92 Jest. Recuperación 09Sg700000bktiXEAQ, trece archivos contrastados. P07_ConsultaInforme asignado a las tres identidades verificadas; seis asignaciones anteriores conservadas, RunReports=false y Login As=false.

Datos, revisiones, papelera, informe estándar sin habilitar y P06 conservados. No repetir instalación, asignaciones o pruebas históricas por continuidad. Solo se comprobó la sesión técnica disponible; faltan los recorridos reales de la consulta como A, B y coordinación y la denegación de informes ajenos. No reactivar Login As ni cambiar contraseñas o políticas para suplir esa falta de acceso. Fase 4 y V1 abiertas, con los demás límites de aceptación intactos. Véanse docs/FASE-4B.md y su evidencia.
