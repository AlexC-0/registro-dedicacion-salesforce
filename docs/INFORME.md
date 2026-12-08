# Consulta de dedicación

## Uso operativo

Abrir **Registro de dedicación → Consulta de dedicación**, seleccionar una semana o intervalo inclusivo de lunes y pulsar **Consultar**. Se muestran detalle y subtotales por semana, miembro y proyecto, en minutos enteros. Cambiar filtros retira los resultados anteriores hasta aplicar la selección nueva. Un error no conserva datos como si correspondiesen al filtro nuevo.

El miembro consulta únicamente lo propio; coordinación, las semanas accesibles de su ámbito. La vista no edita ni crea semanas vacías y conserva histórico inactivo. Hasta 1.000 líneas completas; al superar el límite devuelve `LIMITE_VOLUMEN`, sin detalle ni totales parciales. Acotar el intervalo; una semana que por sí sola supere el límite también falla.

## Contrato y permisos

`P07_InformeService.consultar(String peticionJson)` recibe exactamente `desde` y `hasta`, lunes ISO reales ordenados. El LWC llama imperativamente y valida coherencia de estructura, detalle y sumas. [Contrato completo](ARQUITECTURA.md#contrato-de-consulta-operativa).

`P07_ConsultaInforme` concede clase y pestaña, sin CRUD/FLS, API ni `RunReports`. Requiere los permisos de lectura y `P07_Consultar` existentes. El servicio usa `with sharing`, comprobaciones de esquema y `USER_MODE`. Una relación necesaria inaccesible rechaza el conjunto. Una llamada Apex directa en `runAs` no prueba la autorización de clase que aplica Lightning.

## Informe estándar conservado

**Dedicación semanal en minutos**, en la carpeta **Registro de dedicación**, conserva el nombre API `P07_Dedicacion/DedicacionSemanal`. Está instalado sin habilitación; `P07_InformesLectura` no está asignado y `RunReports=false` efectivo, incluido el perfil.

La concesión histórica de ejecución permitió abrir un informe público de orquestación ajeno, aunque vacío; se retiró porque no respetaba la exclusividad requerida. No se modificaron carpetas ajenas. La navegación a LWC facilita el uso; ocultar una pestaña no constituye autorización.

## Evidencia histórica

El 30/11/2026: A y coordinación obtuvieron tres líneas de A y 105 minutos; B una propia y 60. El histórico inactivo sumó 45 minutos; semana vacía, intervalo, filtros inválidos, recuperación y teclado básico comprobados. Las nueve aperturas de tres informes estándar conocidos terminaron sin ejecución ni datos con error de acceso a `Report`.

[Implementación](CONSULTA-IMPLEMENTACION.md), [recorrido funcional](CONSULTA-VALIDACION.md), [contador singular/plural](CONSULTA-CONTADOR.md) y [matriz de aceptación](ACEPTACION.md). Son evidencias fechadas, no nuevas sesiones de la actualización editorial.
