# Criterios de aceptación V1

## Vista vigente — 30/11/2026

La matriz consolida evidencia por resultado exigido sin equiparar sus niveles. V1 está aceptada y cerrada como demostración con dos excepciones de validación: AC-07 y AC-23 siguen sin demostración concurrente. La [decisión de cierre](ENTREGA-V1.md#estado-y-contenido) conserva ambos requisitos y su resultado técnico. AC-24 quedó demostrado en la [validación final](ENTREGA-V1.md#ac-24-superior-jerárquico-fuera-del-ámbito), con roles y acceso restaurados. AC-07 tiene un intento real inconcluso, documentado en [AC-07.md](AC-07.md): una consulta encontró la cabecera y no se acreditó solapamiento. AC-22 está demostrado en [AC-22.md](AC-22.md), con un único guardado y restauración verificada. Sus variantes de AC-11/21 quedan acreditadas por ese recorrido; La variante jerárquica de AC-14 queda acreditada por AC-24, sin bloques duplicados. Los restantes resultados están acreditados en los niveles indicados, no por cobertura de código. El cierre de versión no completa la validación técnica pendiente de fase 4 ni acredita aptitud productiva.

Referencias: E1B = [instalación](evidencias/FASE-1B.json); E2 = [Apex aislado 2A](evidencias/FASE-2A.json); E3A = [Jest 3A](evidencias/FASE-3A.json); E3B = [sesiones 3B](evidencias/FASE-3B.json); E4 = [fase 4](evidencias/FASE-4.json); EF = [regresión de actualización fallida](evidencias/FASE-4-ACTUALIZACION-FALLIDA.json); E4B = [consulta 4B](FASE-4B.md) y [evidencia](evidencias/FASE-4B.json); E4C = [recorrido 4C](FASE-4C.md) y [evidencia](evidencias/FASE-4C.json). Pruebas E2 en [P07_DedicacionServiceTest.cls](../force-app/main/default/classes/P07_DedicacionServiceTest.cls). Corrección del contador en [REVISION-F4C-01.md](REVISION-F4C-01.md).

| ID | Resultado exigido | Evidencia y ubicación | Parte demostrada | Pendiente concreto o límite | Tipo de comprobación que falta |
|---|---|---|---|---|---|
| AC-01 | Lunes–domingo, cruces de mes/año, sin desplazamiento UTC. | E2: fechasYDuplicados; E3A: calendario/zona; E3B: 23–29/11. | Servidor y calendario simulado, más presentación en sesión real. | Ninguno adicional para el requisito; medianoche y otros husos reales no ensayados. | — |
| AC-02 | 0,25 h = 15 min; inválidos rechazados sin redondear. | E2: rechazoPrecisionAntesDml/cicloCanonicoYNoop; E3B: coma y 0,3; E4: decimal. | Conversión exacta y entrada real; conservación del cero inicial comprobada localmente y corrección desplegada. | Ninguno adicional; no se atribuye nuevo recorrido a cada regresión local. | — |
| AC-03 | 1.440 min diarios aceptados; exceso agregado rechazado. | E2: limiteAgregadoYOmitidas; E3A: agregados; E3B: exceso con borrador. | Frontera exacta en Apex aislado y rechazo integrado. | Ninguno adicional; no es prueba de carga. | — |
| AC-04 | Futuro según fecha del usuario Salesforce. | E2: limiteProyectosYLecturaFutura; E3A: hoy/zona; E3B: días futuros. | Validación de servidor y bloqueo en sesión real. | Ninguno adicional; cambios reales de día/zona no ensayados. | — |
| AC-05 | Cero/vacío elimina; omitidas se conservan. | E2: cicloCanonicoYNoop; E3B: guardados cero/vacío/omisión. | Persistencia y comportamiento real. | Ninguno. | — |
| AC-06 | Histórico inactivo visible y no editable, incluida eliminación. | E2: historicoInactivo; E3B; E4C: 30+15=45. | Defensa de escritura y presentación real del histórico. | Ninguno adicional; desactivación concurrente no ensayada ni añadida como nuevo criterio. | — |
| AC-07 | Una cabecera por usuario/lunes, incluso creación simultánea. | E2: claves y duplicados; E3B; [intento real](AC-07.md) y [evidencia](evidencias/AC-07.json). | Una cabecera y línea nuevas; revisión antigua rechazada y borrador conservado. Intento inconcluso: consultas iniciales de 0 y 1 filas. | Carrera real con dos lecturas vacías y solapamiento superior a la incertidumbre temporal. Evidencia pendiente aceptada como excepción del cierre V1; no superado. | Observador ampliado comprobado en la [entrega final](ENTREGA-V1.md); sigue faltando anclaje temporal. Un intento consumido de tres. |
| AC-08 | Una línea por semana/proyecto/fecha; clave protegida. | E2: cicloCanonicoYNoop, fechasYDuplicados, defensaDetalleDirectoYRestauracion; E3B. | Claves y duplicados en Apex, integridad en datos reales. | Ninguno independiente; el procedimiento A también contrastará líneas, sin sustituir AC-07. | — |
| AC-09 | Fallo posterior a escritura revierte altas/cambios/bajas/resumen/revisión. | E2: rollbackAltaTrasDml y rollbackMixtoIncluyeRevision; ARQUITECTURA, Prueba de rollback. | Apex aislado ejecutado en Salesforce: observa 60 tras alta y 135/revisión 2 tras mezcla; restaura ausencia o 90/revisión 1 y líneas originales. | Ninguno para el fallo transaccional exigido. No se presenta rechazo previo a DML de E3B como rollback posterior. | —; no exige fabricar un nuevo fallo persistente. |
| AC-10 | Pantalla antigua no sobrescribe cambios posteriores. | E2: revisionYRepeticion; E3A; E3B: dos pantallas. | Conflicto real, borrador y reaplicación explícita. | Ninguno; guardados sucesivos no prueban concurrencia. | — |
| AC-11 | Errores/conflictos conservan borrador y no muestran éxito. | E3A; E3B; EF; [AC-22](AC-22.md). | Errores y conflictos reales; cancelación y fallo de lectura en Jest; incertidumbre real con texto/borrador conservados y sin éxito falso tras commit. | Ninguno adicional en el alcance demostrado. | — |
| AC-12 | Sin escritura ajena ni suplantación. | E2: aislamientoPorIdentidad, reparentadoYAccesoAjeno, contratoEstricto; E3B. | Identidad derivada en servidor, pruebas negativas y sesiones reales. | Ninguno en superficies habilitadas. | — |
| AC-13 | Coordinación lee su ámbito y no edita dedicación ajena. | E2: coordinacionSoloLectura; E3B: denegación de guardado; E4C: A visible/B ausente. | Lectura y denegación reales con identidad efectiva. | Ninguno; ausencia de botones en E4C no sustituye la denegación previa. | — |
| AC-14 | Sin acceso ajeno por UI/Apex/API/informe habilitados. | E2: USER_MODE/contrato; E3B: URLs ajenas; E4B: seguridad aislada; E4C: tres funciones y nueve informes impedidos. | Aislamiento en rutas habilitadas; API externa no concedida, informe estándar sin RunReports. | Ninguno independiente; jerarquía acreditada por AC-24. No se declara auditoría de todas las superficies. | — |
| AC-15 | Rutas alternativas denegadas o invariantes respetadas; borrado/restauración. | E2: defensaCabeceraDirecta, defensaDetalleDirectoYRestauracion; E3B: edición estándar denegada. | DML directo rechazado incluso SYSTEM_MODE; undelete real de detalle denegado en test aislado; interfaz denegada. | Ninguno en rutas expuestas. Undelete de cabecera solo revisado estáticamente: no existe ruta legítima para borrar su fixture; no se elimina la defensa para fabricarlo. | —; no se afirma ejecución de esa rama. |
| AC-16 | Consulta operativa con datos/totales y ámbito correctos. | E4B: implementación, Apex/Jest y despliegue; E4C: A=105, B=60, coordinación=105. | Consulta propia real, filtros, vacío e histórico; F4C-01 corregida localmente y desplegada en esta entrega. | Ninguno funcional de habilitación. El informe estándar sigue instalado sin habilitar. | — |
| AC-17 | Última línea borrada conserva cabecera y revisión. | E2: cicloCanonicoYNoop; E3B; E4/E4C: semana 16/11 vacía, revisión 2. | Persistencia y consulta real de cabecera vacía. | Ninguno. | — |
| AC-18 | Claves/revisión/usuario/fecha de identidad/propiedad protegidos. | E2: defensas de cabecera/detalle y reparentado; E3B: edición estándar; E4B: seguridad. | Servidor, CRUD/FLS y rutas ordinarias; sin permiso de escritura directa. | Ninguno adicional; mantiene el límite de undelete de cabecera de AC-15. | — |
| AC-19 | Cambio de semana no pierde borrador sin decisión explícita. | E3A: diálogos; E3B/E4: cancelación/descarte reales; EF: fallo posterior a descarte. | Decisión explícita y cancelación preservadas; limpieza antes de lectura fallida acreditada en Jest. | Ninguno para el cambio de semana. Cerrar/recargar navegador puede perder borrador, limitación visible ajena a ese criterio. | — |
| AC-20 | Teclado, etiquetas y errores comprensibles en cuadrícula. | E3A: semántica/etiquetas; E4: teclado real completo del recorrido básico; E4C: teclado de consulta. | Selectores, celdas, validación, acciones, diálogos, retorno de foco y desplazamiento; consulta con foco/Tab/PageDown. | Ninguno del recorrido acordado. Lector de pantalla, auditoría completa y matriz de dispositivos no ejecutados; no son certificación ni requisitos nuevos. | —; conservar esas limitaciones, no declarar accesibilidad universal. |
| AC-21 | Reenvío confirmado no duplica/reaplica ni incrementa revisión. | E2: revisionYRepeticion; E3A: doble envío; E3B: revisión antigua; [AC-22](AC-22.md). | Reenvío exacto en Apex aislado, pantalla antigua real y reconciliación real tras pérdida de respuesta, sin segundo guardado ni incremento adicional. | Ninguno independiente; no se atribuye un reenvío real a AC-22, que precisamente no lo ejecutó. | — |
| AC-22 | Pérdida de respuesta tras commit: incertidumbre, borrador y reconciliación sin reenvío ciego. | E3A: simulación previa; [AC-22.md](AC-22.md) y [evidencia](evidencias/AC-22.json). | A en dos pestañas: un guardado, respuesta retenida, lectura independiente de revisión 1/15 minutos antes del aborto; borrador conservado, comparación 0/15/15 y adopción sin otra escritura. Restauración verificada. | Ninguno del escenario exigido. No se ensayó caída completa/prolongada de red ni concurrencia. | Demostrado; no repetir por continuidad. |
| AC-23 | Lectura concurrente devuelve revisión/líneas/total del mismo estado confirmado. | E2: bloqueo y contraste secuencial; E3A: respuestas fuera de orden. | Mecanismo revisado y cliente simulado. | Solapar leerSemana y guardarSemana sobre cabecera existente y contrastar respuesta íntegra. Evidencia pendiente aceptada como excepción del cierre V1; no superado. | Bloqueado por la puerta temporal comprobada en la [entrega final](ENTREGA-V1.md); cero intentos de tres. |
| AC-24 | Superior sin pertenencia no gana acceso; retirada de grupo y sin permisos amplios. | E1B; E3B; E4C; [entrega final](ENTREGA-V1.md) y [evidencia](evidencias/VALIDACION-FINAL.json). | B superior temporal de A: URLs ajenas denegadas, controles propios y consulta de 60 minutos correctos; A conserva acceso. UserRecordAccess y comparticiones concordantes. Roles y entorno restaurados. | Ninguno del escenario exigido; no se extiende a otras configuraciones jerárquicas. | Demostrado; excepción temporal cerrada. |
| AC-25 | Resumen al crear/modificar/eliminar, con histórico; máximo diario distinto del semanal. | E2: ciclo/limiteAgregado/rollback; E3B; E4/E4C: 105, 60, histórico 45 y vacío. | Servidor y conciliación real entre detalle, cuadrícula y consulta. | Ninguno independiente; coherencia durante escritura simultánea permanece en AC-23. | Procedimiento C para esa variante. |

Los procedimientos A–D y sus precondiciones están en [ENSAYOS-PENDIENTES.md](ENSAYOS-PENDIENTES.md). El [primer bloque preparado](BLOQUE-AC22.md), AC-22, se ejecutó posteriormente con resultado demostrado y acceso temporal restaurado; su preparación permanece como antecedente. A tiene un intento inconcluso y sigue pendiente; C no se ejecutó por observación insuficiente; D está demostrado y restaurado. No se autoriza repetir B ni ejecutar otros bloques por continuidad.

AC-20 conserva teclado, etiquetas y errores comprensibles. La referencia histórica a lector de pantalla y auditoría completa permanece como límite de cobertura y propuesta de ampliación, no como obligación de certificación para ese requisito. Los recorridos básicos pendientes en 3B se completaron en fase 4; los de la consulta, en 4C. La habilitación operativa e impedimento de informes estándar pendientes en 4/4B quedaron resueltos por la consulta propia y el recorrido 4C. No se borran sus resultados anteriores.

## Antecedentes por fase

Los requisitos y estados siguientes conservan su contexto histórico. Sus columnas de pendientes describen cada corte; para el estado actual prevalece la matriz anterior.

Fase 1A aporta el esquema y fase 1B acredita su instalación y el ajuste de jerarquía. La fase 2A añade evidencia Apex aislada del servicio y sus defensas. Los criterios completos de V1 siguen sujetos a los recorridos de interfaz, sesiones ordinarias y concurrencia que correspondan; no se equipara una prueba de servidor con aceptación funcional completa.

| ID | Escenario | Resultado exigido |
|---|---|---|
| AC-01 | Semana y fechas | Lunes a domingo, incluyendo cruces de mes y año, sin desplazamientos por UTC |
| AC-02 | Conversión | 0,25 horas equivale a 15 minutos; rechazo de valores inválidos sin redondeo |
| AC-03 | Límite diario | 1.440 minutos aceptados; exceso rechazado al sumar todos los proyectos |
| AC-04 | Futuro | Rechazo según fecha actual del usuario en Salesforce |
| AC-05 | Cero y vacío | Eliminación de una celda editable al guardar; celda omitida conservada |
| AC-06 | Proyecto inactivo | Histórico visible y no editable, incluida la eliminación |
| AC-07 | Cabecera única | Una semana por usuario y lunes, también ante creación simultánea |
| AC-08 | Línea única | Una línea por semana, proyecto y fecha, con clave canónica protegida |
| AC-09 | Atomicidad | Provocar un fallo después de al menos una escritura dentro del guardado; comprobar rollback de altas, cambios, bajas, resumen y revisión, sin cambios parciales |
| AC-10 | Revisión | Una pantalla antigua no sobrescribe cambios posteriores |
| AC-11 | Borrador | Errores y conflictos conservan cambios locales y no muestran éxito |
| AC-12 | Propiedad | Un miembro no modifica dedicación ajena ni suplanta usuario |
| AC-13 | Coordinación | Lectura en su ámbito y denegación de edición ajena |
| AC-14 | Fuera del ámbito | Sin acceso a dedicación ajena por interfaz, Apex, API o informe habilitados |
| AC-15 | Rutas alternativas | Restricciones respetadas o rutas denegadas, incluida eliminación y restauración |
| AC-16 | Informe operativo | Datos y totales correctos, con visibilidad ajustada al solicitante |
| AC-17 | Semana vacía | Borrar la última línea conserva cabecera y continuidad de revisión |
| AC-18 | Seguridad del esquema | Claves, revisión, usuario, fechas de identidad y propiedad protegidos |
| AC-19 | Cambio de semana | No se pierde el borrador sin una decisión explícita |
| AC-20 | Accesibilidad | Cuadrícula operable con teclado, etiquetas y errores comprensibles |
| AC-21 | Repetición de petición | Reenviar una petición ya confirmada no duplica registros ni reaplica cambios; conflicto o resultado reconciliado sin incremento adicional de revisión |
| AC-22 | Resultado desconocido | Simular pérdida de respuesta tras confirmar en servidor; conservar borrador, mostrar incertidumbre y reconciliar sin sobrescritura ni reenvío ciego |
| AC-23 | Lectura coherente | Con un guardado concurrente, revisión, líneas y total devueltos corresponden al mismo estado confirmado |
| AC-24 | Jerarquía y ámbito | Una identidad superior en jerarquía sin pertenencia no obtiene acceso; comprobar también retirada del grupo y ausencia de permisos amplios |
| AC-25 | Total semanal | Crear, modificar y eliminar líneas recalcula el resumen, incluyendo histórico inactivo; no confundir el total semanal con el máximo diario |

Estos escenarios no se ejecutaron en las fases 1A y 1B. La evidencia nueva de fase 2A se delimita a continuación.

## Evidencia requerida

Registrar fecha, versión de fuentes, entorno, identidad funcional, procedimiento, resultado y limitaciones. Conservar resultados fallidos relevantes y evitar secretos o datos reales.

Separar inspección estática, compilación, pruebas Apex, pruebas Jest y sesiones funcionales. Una repetición secuencial no demuestra concurrencia y una sesión administrativa no demuestra los permisos de miembro o coordinación.

## Cobertura de fase 2A

Los resultados finales, cobertura de código y huellas se conservan en [STATUS.md](STATUS.md) y [FASE-2A.json](evidencias/FASE-2A.json). Pruebas SeeAllData=false de P07_DedicacionServiceTest; datos y usuarios aislados, sin sesiones funcionales ni transacciones paralelas.

| Criterios | Evidencia de servidor | Pendiente o límite |
|---|---|---|
| AC-01, AC-04 | fechasYDuplicados y limiteProyectosYLecturaFutura: lunes, fuera de semana, cruce de año, futuro y editabilidad | Presentación local, interfaz, medianoche y otras zonas horarias |
| AC-02 | rechazoPrecisionAntesDml y cicloCanonicoYNoop: 0.25, precisión, formato y conversión sin redondeo | Conversión de entrada localizada en LWC |
| AC-03, AC-06 | limiteAgregadoYOmitidas e historicoInactivo: 1.440, exceso con celdas omitidas, histórico visible y no modificable | Interfaz y desactivación simultánea real |
| AC-05, AC-17 | cicloCanonicoYNoop: cero/vacío/null, omisión, cabecera vacía y continuidad | Presentación y borrador |
| AC-07, AC-08 | cicloCanonicoYNoop, fechasYDuplicados, aislamientoPorIdentidad: claves canónicas y duplicados de petición | Carrera real de creación; clasificación de errores de colisión simulada |
| AC-09 | rollbackAltaTrasDml y rollbackMixtoIncluyeRevision: escrituras observadas antes del fallo y restauración exacta | Sin concurrencia real ni pérdida de comunicación |
| AC-10, AC-21 | revisionYRepeticion: revisión antigua y repetición rechazadas sin cambios adicionales | Conflicto entre pantallas reales |
| AC-12, AC-14 | aislamientoPorIdentidad, reparentadoYAccesoAjeno, contratoEstricto: propiedad derivada, sin acceso ajeno USER_MODE ni suplantación | API con cada sesión, LWC e informe |
| AC-13 | coordinacionSoloLectura: compartición aislada Read, consulta y denegación de guardado | Regla real de ámbito, grupos y sesiones |
| AC-15, AC-18 | defensaCabeceraDirecta, defensaDetalleDirectoYRestauracion, reparentadoYAccesoAjeno y seguridadCrudFlsPermiso | Restauración de cabecera solo revisada en código; no se elude su bloqueo de borrado para fabricar un fixture |
| AC-23 | Lectura bajo bloqueo implementada; cicloCanonicoYNoop contrasta revisión, líneas y total secuenciales | Lectura y escritura realmente concurrentes |
| AC-25 | cicloCanonicoYNoop, limiteAgregadoYOmitidas, historicoInactivo y rollbackMixtoIncluyeRevision | Informe e interfaz; el máximo es diario, no semanal |
| AC-11, AC-16, AC-19, AC-20, AC-22 | Sin ejecución en fase 2A | Borrador, informe, cambio de semana, accesibilidad y resultado desconocido |
| AC-24 | Se conserva el ajuste instalado de fase 1B, sin volver a modificarlo | Jerarquía, retirada de miembros y sesiones ordinarias |

Las aserciones de CRUD, FLS y permisos personalizados son explícitas y se complementan con USER_MODE; runAs no se presenta como comprobación suficiente por sí solo. Ningún criterio de concurrencia real se cierra con llamadas consecutivas. Los límites de lectura y el protocolo quedan documentados para la fase LWC.

## Cobertura de fase 3A

Las pruebas Jest de p07DedicacionSemanal y modelo.js usan respuestas Apex simuladas como texto JSON y stubs explícitos de componentes base y diálogo. Su ejecución comprueba comportamiento del cliente, no permisos, persistencia ni concurrencia en Salesforce. Resultados y huellas en [STATUS.md](STATUS.md) y [FASE-3A.json](evidencias/FASE-3A.json).

| Criterios | Comprobación local de frontend | Límite pendiente |
|---|---|---|
| AC-01, AC-04 | Siete días, cruce de año, calendario, zona Salesforce simulada, corrección por hoy del servidor y días futuros bloqueados | Zona y reloj reales de cada sesión |
| AC-02, AC-03 | Coma/punto, cuartos exactos, rechazo sin redondear, suma diaria con omitidas e inactivas | Recorrido integrado con Apex y controles base reales |
| AC-05, AC-06, AC-17 | Vacío explícito, vuelta al original, histórico inactivo visible y solo lectura | Persistencia y resumen reales ya tienen evidencia Apex; falta sesión funcional |
| AC-10, AC-11, AC-21 | Error resuelto con ok=false conserva borrador; conflictos, selección y reaplicación explícita; doble envío impedido | Conflicto entre sesiones reales |
| AC-19 | Cambio de semana, actualización y descarte requieren decisión; cancelar conserva | Interacción real del diálogo y navegación fuera del componente |
| AC-20 | Tabla semántica, etiquetas por celda, región desplazable y foco de error comprobados en DOM | Teclado, lector de pantalla, contraste y controles reales |
| AC-22 | Transporte perdido, coincidencia posterior sin atribuir causalidad y reconciliación fallida | Pérdida de respuesta real después de confirmar en servidor |
| AC-23 | Respuestas y errores de lectura fuera de orden no reemplazan la selección vigente | Lectura/escritura concurrentes del backend |
| AC-25 | Totales por fila, día y semana del estado propuesto; totales indeterminados si hay texto inválido | Comparación integrada con resumen e informe reales |
| Límites del contrato | 140 celdas, veinte proyectos, 60.000 caracteres y revisión superior al entero seguro; sin fragmentar peticiones | Uso ordinario con catálogo y datos ficticios |

AC-07, AC-08, AC-09, AC-12 a AC-16, AC-18 y AC-24 no reciben nuevas pruebas de seguridad, transacción o informe por ejecutar Jest. Se mantiene la evidencia Apex anterior y sus límites. Ningún criterio completo de V1 se cierra únicamente con esta entrega de frontend.

## Evidencia funcional de fase 3B

Sesiones reales de A, B y coordinación mediante Login As, contrastadas con sus identidades privadas. No se empleó la cuenta administrativa para simular permisos funcionales.

| Criterios | Evidencia nueva | Límite conservado |
|---|---|---|
| AC-01, AC-02, AC-04 | Semana real del 23 al 29; coma decimal, minutos exactos, rechazo de 0,3 y días futuros deshabilitados | Otros husos, cambio de día y cruces temporales no ensayados aquí |
| AC-03, AC-11, AC-19 | Exceso diario rechazado con borrador; cancelación de los tres diálogos y descarte explícito | No se atribuye nueva prueba de carga ni pérdida de transporte |
| AC-05, AC-17 | Cero/vacío eliminan; omitidas conservadas; semana vacía con cabecera y revisión 2 | Sin purga ni restauración manual de registros |
| AC-06, AC-25 | Histórico desactivado después de dos guardados válidos, visible y bloqueado; total 105 contrastado con líneas y resumen | No se demuestra desactivación simultánea con un guardado |
| AC-08, AC-10, AC-21 | Sin claves activas duplicadas; pantalla antigua rechazada; selección inicial vacía, reaplicación explícita y una petición al doble envío | No acredita AC-07 de carrera de creación ni colisión simultánea |
| AC-09 | Petición con una celda válida y otra inválida rechazada sin cambios, antes de DML | El rollback después de escrituras sigue acreditado solo por Apex histórico |
| AC-12, AC-13, AC-14 | A y B guardan lo propio y no abren registros conocidos del otro; coordinación lee A y no B | No equivale a cobertura de todas las superficies de la plataforma |
| AC-15, AC-18 | Edición estándar denegada incluso sobre semana propia; coordinación también denegada por servicio | API externa no habilitada ni ensayada; no se ampliaron permisos |
| AC-24 | Retirada del grupo, recálculo, pérdida de acceso real y restauración comprobados | Superior jerárquico sin pertenencia no ensayado |
| AC-20 | Etiquetas, controles y diálogos reales; foco visible y paso con Tab; desbordamiento y desplazamiento programático | Navegación integral, flechas/rueda y lector de pantalla no acreditados |
| AC-16, AC-22, AC-23 | Sin evidencia nueva de informe, pérdida de respuesta tras commit o lectura/escritura simultáneas | Se mantienen pendientes |

El escenario de dos pantallas corresponde al mismo usuario y a guardados sucesivos con revisión antigua. La consulta de coordinación y las denegaciones se contrastaron también por URL directa, además de la lista con las dos semanas de A. Los resultados técnicos y funcionales se complementan; no se intercambian.

Para completar la revisión manual de accesibilidad: abrir una sesión funcional legítima, recorrer fecha, selector, celdas, errores y diálogos usando solo teclado; reducir la anchura, enfocar la región de cuadrícula y verificar acceso a columnas finales y totales mediante desplazamiento horizontal. Comprobar cancelación, retorno de foco y lectura de etiquetas y errores con lector de pantalla. Registrar resultados observados, sin dar por superadas las interacciones que la automatización no acreditó.

La fase no cierra V1. El informe operativo corresponde a la entrega posterior; los límites anteriores no se consideran aceptados por omisión. Véanse [STATUS.md](STATUS.md) y [FASE-3B.json](evidencias/FASE-3B.json).

## Evidencia y límites de fase 4

Se corrigió la pérdida del cero inicial al escribir un decimal en una celda vacía: el LWC conserva el texto en edición separado del borrador significativo. La regresión nueva falló antes de corregir; después, 49/49 pruebas Jest en dos suites satisfactorias. Validación 0Afg700000LIaTyCAL y despliegue 0Afg700000LIPVKCA5: Succeeded, un bundle, NoTestRun. Recuperación 09Sg700000bjuwnEAA: cinco archivos coincidentes. Sin cambios de Apex o modelo ni pruebas Apex nuevas.

| Criterio | Evidencia obtenida | Estado o límite |
|---|---|---|
| AC-16 | A=105, B=60 y coordinación=105 de A; tres, una y tres filas | Permiso retirado al terminar; habilitación pendiente |
| AC-06, AC-17 | Dos líneas históricas y 45 minutos; semana vacía sin detalle y cabecera conservada | Sin ensayo de desactivación concurrente |
| AC-14 | Informe P07 respeta ámbito; informe P06 denegado a las tres identidades | Informe público ajeno accesible; retiradas las tres asignaciones de informes |
| AC-20 | Teclado real: selectores, celdas, errores, acciones, diálogos, foco y desplazamiento horizontal | Cobertura básica realizada; lector de pantalla y auditoría completa pendientes |
| AC-25 | A: 1,75 h, cabecera e informe 105; B: 1 h, cabecera e informe 60; coordinación: cabecera de A e informe 105 | Cuadrícula propia de coordinación con 0 h, no representa A |

Las tres asignaciones de P07_InformesLectura se retiraron tras comprobar acceso a un informe público ajeno. Permanecen las seis asignaciones explícitas anteriores y RunReports=false en los conjuntos efectivos, incluido el perfil, de A, B y coordinación. El informe, la carpeta y la pestaña permanecen instalados; su ejecución funcional queda deshabilitada. No se modificaron carpetas de otros proyectos.

Las pruebas del informe se realizaron antes de retirar el permiso. La fase y V1 permanecen abiertas: resolver la habilitación compatible con el aislamiento. El borrador de teclado se descartó expresamente, con cero peticiones de guardado y datos/revisiones conservados. Login As restaurado a false y SecuritySettings sin diferencias.

No se rebajan criterios de concurrencia real, resultado desconocido, lectura/escritura simultánea ni jerarquía. [FASE-4.json](evidencias/FASE-4.json) distingue instalación, corrección, pruebas locales, sesiones reales y capacidad final.

## Regresión de descarte antes de lectura fallida

AC-11, AC-19 y AC-25 incorporan evidencia local adicional: con 60 minutos confirmados y texto «2», aceptar el descarte y fallar la lectura deja celda «1», total «1 h», sin cambios pendientes y Guardar deshabilitado. Cuatro regresiones reproducen el defecto antes de corregir, cubriendo actualización y cambio de semana con rechazo de promesa y ok=false. Tres casos de cancelación conservan texto y borrador; otro contrasta cancelar y aceptar la adopción del estado actual.

La batería final supera 57 pruebas, incluida escritura decimal carácter a carácter. Son simulaciones Jest; no una nueva demostración funcional en Salesforce ni cierre de accesibilidad. El bundle se validó, desplegó y recuperó por separado. Fase 4 y V1 siguen abiertas. Véase [FASE-4-ACTUALIZACION-FALLIDA.json](evidencias/FASE-4-ACTUALIZACION-FALLIDA.json).

## Cobertura de la consulta propia de fase 4B

AC-16 conserva su resultado exigido y utiliza ahora P07_InformeService y p07InformeDedicacion como mecanismo operativo. El informe estándar continúa instalado sin habilitación. No se reduce el requisito de aislamiento ni se acepta por omisión.

| Criterios | Evidencia nueva | Límite pendiente |
|---|---|---|
| AC-13, AC-14, AC-18 | Apex aislado: ámbito, operación, CRUD/FLS y relaciones; tres asignaciones de clase/pestaña sin RunReports | Sesiones ordinarias, puerta de clase de Lightning y denegación real de informes ajenos |
| AC-06, AC-16, AC-17, AC-25 | Histórico, vacío, papelera y totales probados; consulta completa o error de volumen | No es prueba de rendimiento ni demostración integrada de las tres identidades |
| AC-20 | Jest: etiquetas, controles, foco y tablas; filtros y datos coherentes | Teclado real de la nueva vista, controles base y lector de pantalla |
| AC-11, AC-19 | Las 57 regresiones existentes vuelven a pasar junto a 35 pruebas nuevas | No se repitieron guardados reales ni se modificó la cuadrícula |

Validación y despliegue finalizados con 26/26 pruebas Apex; no equivalen a aceptación funcional. Continúan pendientes concurrencia real, resultado desconocido, lectura simultánea coherente y superior jerárquico sin pertenencia, además de los límites anteriores. Fase 4 y V1 abiertas. Resultados y preservación en [FASE-4B.md](FASE-4B.md) y [FASE-4B.json](evidencias/FASE-4B.json).

## Evidencia funcional de fase 4C

| Criterios | Resultado observado | Límite |
|---|---|---|
| AC-13, AC-14, AC-16 | Consulta real A=105, B=60, coordinación=105 de A sin B; clase accesible desde Lightning | No se retiran permisos para repetir denegaciones de clase ni se ejecutan escrituras |
| AC-06, AC-17, AC-25 | Histórico inactivo: 30+15=45; semana vacía y revisión 2 conservada; detalle y totales conciliados | Sin cambios concurrentes de catálogo |
| AC-14 | Nueve intentos de los tres informes estándar conocidos impedidos con error de acceso a Report, sin datos | Contenedor visible; no equivale a ejecución ni a auditoría de todos los informes |
| AC-16 | Filtros pendientes/aplicados coherentes, selecciones inválidas rechazadas y recuperación correcta | Volumen y respuestas fuera de orden conservan la evidencia automatizada previa |
| AC-20 | Teclado real, foco de error/resumen, salida por Tab, tablas a 800 × 700 y PageDown hasta la última | Sin lector de pantalla ni auditoría completa |

F4C-01: pluralización «1 líneas», sin efecto en minutos o acceso; pendiente al terminar 4C y corregida posteriormente en [REVISION-F4C-01.md](REVISION-F4C-01.md). No se cierran fase 4 ni V1 ni se rebajan criterios de concurrencia, resultado desconocido, lectura concurrente o superior jerárquico sin pertenencia. Login As=false restaurado y sesión técnica recuperada. Véanse [FASE-4C.md](FASE-4C.md) y [FASE-4C.json](evidencias/FASE-4C.json).

## Resultado de AC-22

El 30/11/2026, sobre 81e91ce43674a947cef25ec72753ca22bc394497, la respuesta del único guardado se retuvo hasta que una lectura independiente confirmó revisión "1", una línea y 15 minutos. Tras abortar su entrega, A conservó texto y borrador, observó incertidumbre y reconcilió mediante comparación/adopción confirmada sin otro guardado. Se conservan SEM-000003 y DED-000007. Login As=false, SecuritySettings original y sesión técnica recuperada; histórico y P06 sin diferencias. Véanse [AC-22.md](AC-22.md) y [AC-22.json](evidencias/AC-22.json).

Resultado real, sin mocks nuevos, pruebas Jest/Apex o cambios de producto. No acredita los ensayos AC-07/23/24 ni cierra fase 4 o V1.

## Resultado del intento AC-07

El 30/11/2026 se conservaron SEM-000004 y DED-000008 del 02/11, revisión 1 y 30 minutos. La pestaña perdedora mantuvo 0,25 h sin reenviar. Las trazas correlacionadas muestran cero filas en la consulta ganadora y una en la perdedora; REVISION_DESACTUALIZADA no acredita una carrera de creación. El anclaje temporal observado tampoco demuestra solapamiento. Parada tras un intento, sin cambios de producto ni defecto observado; restauración e integridad verificadas. [AC-07.md](AC-07.md) y [AC-07.json](evidencias/AC-07.json) conservan resultados y límites. AC-07, fase 4 y V1 permanecen abiertos.

## Antecedente: validación final y propuesta de entrega

La [entrega V1](ENTREGA-V1.md) consolida AC-24 demostrado, la puerta temporal ejecutada y los bloqueos de AC-07/23. Dieciocho fuentes coincidentes, conversión local correcta y entorno restaurado; sin cambios de producto ni nuevas suites. Se mantienen los 25 criterios y sus niveles de evidencia. Cero nuevos intentos AC-07 y cero AC-23; no se reinicia ningún contador. La aceptación y fase 4 permanecen abiertas.
