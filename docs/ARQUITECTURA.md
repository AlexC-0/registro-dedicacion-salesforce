# Arquitectura y guardado

## Componentes y contratos

Modelo privado con cabecera semanal y detalle dependiente. `P07_DedicacionService`, `P07_SemanaGuard` y `P07_DedicacionGuard` implementan lectura, guardado y defensas; `p07DedicacionSemanal` mantiene el borrador. `P07_InformeService` y `p07InformeDedicacion` implementan la consulta operativa. Los identificadores instalados se conservan. No hay Flow, Batch, programación ni integraciones.

## Contrato del servicio

Métodos estáticos `@AuraEnabled`, invocados imperativamente, que devuelven texto JSON:

- `leerSemana(String inicioSemana)`: lunes ISO `AAAA-MM-DD`; identifica al usuario conectado. No es cacheable: obtiene un bloqueo transaccional.
- `guardarSemana(String peticionJson)`: exactamente `semana`, `revisionEsperada` y `cambios`; cada cambio contiene exactamente `proyectoId`, `fecha` y `horas`. No admite identidad, propietario, clave ni revisión nueva.

~~~json
{"semana":"2026-11-16","revisionEsperada":"0","cambios":[{"proyectoId":"PROYECTO_ID","fecha":"2026-11-16","horas":"1.25"}]}
~~~

`PROYECTO_ID` debe proceder del catálogo accesible. Horas como texto decimal con punto, sin signo, exponente, coma o ceros iniciales, hasta dos decimales, múltiplos de 0.25 entre 0 y 24. Un número JSON se rechaza; la interfaz convierte la coma válida a punto. Se valida antes de DML, sin redondeo.

Omitir una celda la conserva. Cero, null o texto vacío/blanco elimina una celda editable. No se repite proyecto/fecha, tampoco mediante representaciones distintas del mismo Id. Máximo 140 cambios, 20 proyectos distintos por petición y 60.000 caracteres. La revisión es texto entero no negativo, sin ceros iniciales y hasta 18 dígitos. Una semana inexistente requiere `"0"`; un guardado sin cambios efectivos comprueba permisos/revisión sin crear cabecera ni incrementarla.

Éxito: `ok=true`, `errores=[]` y `estado` con `semana`, `hoy`, `revision`, `existe`, `puedeGuardar`, `proyectos`, `entradas`, `dias` y `totalMinutos`. Los proyectos contienen `id`, `nombre`, `codigo`, `activo`, `editable`; las entradas, `proyectoId`, `fecha`, `minutos`, `editable`; los siete días, `fecha`, `minutos`, `editable`. Sin cabecera: `existe=false`, revisión `"0"`, entradas vacías y total cero.

Error: `ok=false`, `estado=null`, `errores` con `codigo`, `mensaje`, `proyectoId` y `fecha` (nulos si no se conocen). Se devuelve el primer error. Códigos: `VALIDACION`, `ACCESO_DENEGADO`, `REVISION_DESACTUALIZADA`, `CONFLICTO_CREACION`, `CONTENCION`, `FALLO_TECNICO`. No expone consultas, trazas o mensajes internos. Los límites no capturables de plataforma pueden abortar sin sobre JSON.

Catálogo: activos accesibles más inactivos referenciados. Si falta acceso a una relación necesaria se rechaza el conjunto. Máximo defensivo de 1.000 proyectos y 700 líneas por semana, sin truncamiento. Siete días de cuartos y 1.440 minutos diarios permiten como máximo 672 líneas no vacías.

## Autorización y transacción

`with sharing`, `P07_Consultar` y, al guardar, `P07_GuardarPropia`. Comprobaciones Read/FLS y consultas `USER_MODE`. La cabecera se selecciona por clave canónica, usuario y propietario propios, incluso con semanas ajenas compartidas. Los permisos ordinarios no conceden Create/Edit/Delete; el DML interno en `SYSTEM_MODE` queda acotado al estado autorizado y al contexto privado de los triggers.

1. Capturar `Date.today()` del solicitante; validar forma, lunes, fechas y precisión.
2. Savepoint; buscar cabecera propia con `FOR UPDATE`, releerla y comparar revisión. La lectura utiliza el mismo bloqueo.
3. Leer líneas y bloquear proyectos modificados por Id en orden estable, uno a uno. La cabecera se bloquea antes que los proyectos.
4. Construir el estado final con celdas omitidas e histórico. Rechazar cambios a inactivos, incluso cero o valor idéntico, fechas futuras y exceso agregado diario de 1.440 minutos.
5. Si hay cambios efectivos y falta cabecera, crearla canónica; aplicar bajas, cambios y altas, incrementar revisión una vez y contrastar el resumen con las líneas.
6. Ante error capturable, rollback; limpiar el contexto y liberar savepoint al salir. Sin reintentos automáticos ni éxitos parciales.

La clave única protege una fila aún inexistente; el bloqueo no la protege antes del alta. La clasificación de colisiones se probó con códigos simulados, sin carrera acreditada. Repetir una petición confirmada con su revisión original produce conflicto sin otra escritura. Una lectura sin cabecera puede devolver el estado vacío anterior a una creación concurrente. El catálogo no promete una instantánea global.

## Rutas alternativas y rollback

Los triggers solo admiten operaciones y valores previstos por el contexto privado del servicio. No hay flag público ni permiso de bypass; sus entradas comprueban `Trigger.isExecuting`. Protegen identidad, claves, revisión, propietario, relación y resumen; rechazan escritura directa, borrado de cabecera/cascada, reparentado y restauración no autorizada. Las semanas vacías conservan cabecera y revisión. El catálogo se administra fuera del servicio.

Las pruebas aisladas observaron escritura antes del fallo: alta con 60 minutos y mezcla con 135/revisión 2; el rollback recuperó ausencia o 90/revisión 1 y las líneas originales. El punto de fallo solo opera en tests. La restauración de cabecera tiene revisión estática, sin fabricar un borrado eludiendo su defensa.

## Cliente y recuperación

Separar texto decimal en edición, borrador significativo y estado confirmado. Mantener revisión como texto, un único envío, descarte confirmado, respuestas fuera de orden ignoradas y borrador ante errores. En conflicto o incertidumbre, consultar estado actual, comparar antes/solicitado/ahora y decidir qué reaplicar o descartar; incorporar selección no guarda. Coincidencia de valores no acredita qué petición los persistió. Cerrar o recargar el navegador puede perder el borrador.

AC-22 demostró un guardado confirmado con respuesta perdida, lectura independiente y adopción sin segundo guardado. AC-07/23 mantienen pendientes concurrentes; los mecanismos y tests secuenciales no los sustituyen.

## Contrato de consulta operativa

`P07_InformeService.consultar(String peticionJson)` recibe exactamente `desde` y `hasta`, lunes ISO reales con `desde <= hasta`; repetir el lunes para una semana. No admite identidad o criterios arbitrarios ni impone duración máxima al intervalo.

Éxito: `ok=true`, `errores=[]`, `resultado` con `desde`, `hasta`, `completo=true`, `limiteLineas=1000`, `numeroLineas`, `totalMinutos`, `semanas`. Cada semana: `inicio`, `totalMinutos`, `miembros`; cada miembro: `id`, `nombre`, `totalMinutos`, `proyectos`; cada proyecto: `id`, `nombre`, `codigo`, `activo`, `totalMinutos`, `detalle`; cada detalle: `id`, `fecha`, `minutos`. Todas las sumas derivan de esas líneas. Vacío es éxito con semanas vacías y contadores cero.

Error: `ok=false`, `resultado=null` y errores con `codigo`/`mensaje` seguros. Códigos: `VALIDACION`, `ACCESO_DENEGADO`, `LIMITE_VOLUMEN`, `FALLO_TECNICO`. Solicita hasta 1.001 líneas y rechaza el conjunto si supera 1.000, sin paginación, truncamiento o totales parciales; una semana individual también puede excederlo.

Solo lectura, sin DML, bloqueos ni Analytics API. `with sharing`, `P07_Consultar`, acceso a clase, Read/FLS y `USER_MODE`. Miembros con `P07_GuardarPropia`: usuario y propietario propios; coordinación: semanas accesibles por compartición. Una relación necesaria inaccesible rechaza el conjunto. Los nombres de miembro proceden de la relación de usuario sin ampliar permisos sobre User.

El cliente distingue filtros pendientes y consultados, retira resultados al cambiar filtros o fallar e ignora respuestas antiguas. No crea semanas ni incluye eliminados; conserva histórico inactivo. `RunReports=false`; el informe estándar sigue instalado. [Acceso](ACCESO.md), [aceptación](ACEPTACION.md) y [fuentes históricas](STATUS.md#evidencias-históricas).

Referencia técnica: [exposición de métodos Apex a LWC](https://developer.salesforce.com/docs/platform/lwc/guide/apex-expose-method.html).
