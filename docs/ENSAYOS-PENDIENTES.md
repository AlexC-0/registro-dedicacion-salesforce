# Ensayos pendientes de demostración

V1 está cerrada con las excepciones de validación AC-07 y AC-23 aceptadas. Este documento conserva procedimientos para una [continuidad futura](ENTREGA-V1.md#continuidad-futura) sin fecha ni autorización de inicio. Los ensayos pendientes no bloquean esta aceptación ni se consideran superados.

Preparación del 30/11/2026 sobre c454daa9418f69e4e46b47546ea9d98a4ea43709 y la corrección F4C-01. **Procedimiento B ejecutado posteriormente y AC-22 demostrado:** [resultado](AC-22.md) y [evidencia](evidencias/AC-22.json). El procedimiento A tiene un intento real inconcluso, con acceso y trazas restaurados: [AC-07](AC-07.md). C sigue sin ejecutar por falta de observación suficiente; D se ejecutó y quedó demostrado/restaurado en la [entrega final](ENTREGA-V1.md). La autorización temporal de B está cerrada; sus pasos se conservan como preparación histórica, sin habilitar una repetición. No autorizan por sí mismos datos nuevos, accesos temporales, trazas ni cambios de roles. La [matriz vigente](ACEPTACION.md) identifica los dos resultados todavía sin demostración concurrente; no se añade una batería de funcionalidades.

## Mecanismos revisados y precondiciones comunes

P07_DedicacionService.leerSemana y guardarSemana son llamadas imperativas existentes. Ambos buscan la cabecera propia con FOR UPDATE y la releen. El guardado establece savepoint, comprueba revisión, bloquea proyectos por Id, escribe detalles y revisión y contrasta el resumen. Una cabecera inexistente no queda bloqueada: la clave única resuelve la carrera de alta. No hay reintentos automáticos. El punto falloDespuesDml solo funciona en tests; no se usará para ensayos persistentes.

En el cliente, guardar captura fallos de transporte y pasa a recuperación desconocida conservando borrador. consultarActual lee y compara; aceptarActual requiere confirmación y adopta sin guardar. No se cambiará este código para instrumentar los ensayos. Los métodos públicos existentes se invocarán desde Lightning con la identidad ordinaria, nunca mediante runAs administrativo presentado como sesión real.

Antes de cada bloque: verificar raíz/rama/diff, fuentes instaladas, organización y cuenta técnica contra el registro privado; destino explícito p06-renovaciones-dev, API 65.0. Inventariar P07 con papelera, revisiones y SystemModstamp; inventario de conservación P06, permisos, pertenencias, roles, SecuritySettings y sesiones. Separar baseline histórico de registros nuevos identificados por sus IDs. El baseline posterior a AC-22 contenía cuatro cabeceras, cinco líneas activas y tres eliminadas. Tras el intento AC-07 son cinco cabeceras, seis líneas activas y tres eliminadas; conservar también SEM-000004/DED-000008 del 02/11, revisión 1 y 30 minutos. Conservar tanto las tres cabeceras y cuatro líneas activas anteriores como SEM-000003/DED-000007 del 09/11; no alterar ninguna para preparar otros casos.

La lectura técnica del 30/11 confirma tres identidades P07 activas, sin rol, con Salesforce Platform; licencias Salesforce 4/4 y Platform 3/6. No existen roles con prefijo P07_. Es una observación fechada, no una reserva de capacidad. A está en P07_MiembrosAmbito; B está fuera de ese grupo y del receptor P07_CoordinacionAmbito; ambos acceden al catálogo por P07_Participantes. Coordinación mantiene su función actual.

Seleccionar semanas pasadas ausentes para A mediante inventario y leerSemana: empezar por 2026-11-09 y retroceder de siete en siete, excluyendo las semanas históricas y las reservadas para otros bloques. Exigir existe=false, revisión "0", entradas vacías y fecha no futura según hoy del servidor. Si no coinciden, elegir otra antes de escribir y registrar el lunes exacto. Seleccionar solo proyectos activos y editables devueltos por el servicio; no usar identificadores inventados ni claves manuales.

## Necesidades de acceso y autorizaciones futuras, agrupadas

| Bloque | Acceso o cambio concreto | Restauración y límites |
|---|---|---|
| B / AC-22, histórico ejecutado | Sesión legítima de A y dos pestañas de esa identidad; un guardado nuevo de una celda, interceptación local de su respuesta y lecturas. Si no existe acceso autónomo, nueva autorización específica de Login As temporal solo para A. | Sin cuentas, contraseñas, correos, grants de API ni RunReports. Retirar interceptores, cerrar sesión delegada y verificar Login As=false y SecuritySettings original. Conservar la nueva cabecera/línea y toda evidencia. |
| A / AC-07 | Dos pestañas de A, máximo tres intentos con una semana nueva por intento y dos proyectos activos distintos. TraceFlag temporal solo de A y DebugLevel propio para correlacionar transacciones. | Retirar únicamente trazas/nivel propios, conservar logs privados y recibos sanitizados. Como máximo tres cabeceras ganadoras y tres líneas si se cumple la invariancia. No borrar para reintentar. |
| C / AC-23 | Dos pestañas de A, trazas temporales como A, hasta tres intentos; hasta catorce celdas por semana nueva, dos proyectos activos. | Conservar hasta tres cabeceras y 42 líneas nuevas, sin tocar histórico. Retirar solo auxiliares de observación. Sin esperas artificiales de CPU o nuevos endpoints. |
| D / AC-24 | Sesiones reales de A y B; dos roles temporales exclusivos P07, B superior y A subordinado; recuperar sus valores UserRoleId previos. | Sin nuevos usuarios/licencias, sin tocar pertenencias, permisos, reglas o roles P06. Restaurar ambos UserRoleId antes de retirar los roles nuevos; esperar recálculo y contrastar conservación. Si las reglas existentes impiden aislar la rama, detener ese bloque. |

Login As de 4C está cerrado; la autorización de aquel recorrido no se reutiliza. Para A/C/D, si tampoco hay sesiones autónomas, la siguiente autorización debe identificar las funciones y la ventana concretas. Todas estas necesidades se deciden por bloque antes de empezar; no se activan durante esta preparación. Los cambios de configuración se encapsularán en salida protegida con restauración aun cuando falle el ensayo. No se tocarán trazas ajenas ni se purgarán logs para liberar cuota.

## Evidencia temporal común de A y C

Dos clics cercanos, intervalos HTTP que se cruzan o una revisión antigua no acreditan por sí solos transacciones Apex solapadas. Preparar dos páginas independientes de A con igual lectura inicial; liberar sus acciones mediante una barrera local común, sin esperar la respuesta de la primera. Si Lightning agrupa o serializa las llamadas, el intento es inconcluso.

Antes de escribir, comprobar con una lectura existente que el registro temporal de A permite identificar método, usuario y eventos de consulta. Para el futuro ensayo, usar DebugLevel propio con Database=INFO y ApexCode=FINER, vigencia corta (por ejemplo quince minutos) y sin niveles detallados de variables innecesarios. No reemplazar una traza previa de otro trabajo; resolver esa precondición antes del bloque.

Conservar los dos ApexLog completos en privado, sus IDs, StartTime, DurationMilliseconds y eventos EXECUTION_STARTED/FINISHED, CODE_UNIT/METHOD y SOQL/DML. Relacionarlos con método, usuario, lunes, orden y petición mediante los eventos disponibles; no basta emparejarlos por proximidad. Producir intervalos en una única escala temporal del servidor y documentar su precisión. El valor relativo entre paréntesis es nanosegundos desde el comienzo de la petición; **no comparar esos valores directamente entre logs distintos**. Normalizar zona/hora con los metadatos y resolver cruces de segundo/día.

Exigir intersección estricta de los intervalos, mayor que la incertidumbre de reloj/registro, y los eventos de acceso a cabecera descritos en cada caso. No tomar la suma de duraciones como prueba de solapamiento. Logs truncados, correspondencia ambigua o precisión insuficiente dejan el resultado inconcluso. Hasta tres intentos separados; conservar cada resultado y detener al obtener evidencia suficiente o alcanzar el límite. No introducir bucles de consumo, sleeps Apex ni cambios de lógica para forzar una carrera.

Referencia del formato: [Debug Logs, Apex Developer Guide](https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/salesforce_apex_developer_guide.pdf). La obtención de logs y la precisión de sus marcas deben verificarse en la ejecución; hoy solo se ha revisado el mecanismo.

## A. AC-07 — Creación concurrente de una semana

Intento del 30/11/2026 inconcluso: una consulta inicial encontró cabecera y no se obtuvo un anclaje temporal común con precisión suficiente. La [evidencia](AC-07.md) conserva el resultado y la restauración. Antes de una nueva ejecución debe resolverse la observabilidad; no reutilizar el 02/11 ni reactivar la excepción cerrada por continuidad. El procedimiento siguiente conserva sus criterios de éxito. El [diagnóstico local posterior](AC-07-DIAGNOSTICO.md) precisa la evidencia y propone únicamente una comprobación de observación con lecturas, aún sin ejecutar. No hay método temporal común validado. El contador permanece en uno de tres intentos consumidos; una continuación no lo reinicia. La comprobación posterior del observador se ejecutó en la [entrega final](ENTREGA-V1.md) y no resolvió el anclaje de servidor: no se consumieron más intentos.

1. Con acceso autorizado a A y trazas acotadas, reservar un lunes nuevo S. Leerlo desde ambas páginas: revisión "0", inexistente. Conservar solicitudes y respuestas sanitizadas.
2. Preparar página 1 con 0,25 h en proyecto activo P1 el lunes S y página 2 con 0,50 h en proyecto activo P2 el mismo día. P1 y P2 deben ser distintos y accesibles para evitar que el mismo bloqueo de proyecto serialice innecesariamente el caso; si falta un segundo proyecto, parar, no crear catálogo por iniciativa propia.
3. Armar la observación y liberar ambos Guardar desde la barrera común, una sola vez por página. Capturar los dos sobres reales y estados del borrador. No reenviar el perdedor.
4. Para acreditar carrera de alta, además del solapamiento de ejecución, localizar las dos consultas de cabecera con cero filas, anteriores a la inserción ganadora. Si una consulta ya encontró cabecera, solo hay conflicto de revisión observado: no se da por demostrada la carrera de creación.
5. Esperar resultados finales. Se espera exactamente un éxito y otro conflicto CONFLICTO_CREACION o CONTENCION según plataforma. REVISION_DESACTUALIZADA se conserva como resultado válido de protección, pero sin las dos lecturas vacías no prueba esa carrera. Otro error exige diagnóstico, no aceptación automática.
6. Leer de nuevo y contrastar consulta técnica por propietario/lunes: una cabecera activa, revisión "1", una línea de 15 o 30 minutos según ganador, total coincidente; cero efectos parciales del perdedor y claves únicas. Verificar conservación del borrador perdedor y ausencia de reenvío automático.
7. Guardar evidencia de persistencia, solicitudes, sobres, solapamiento y ambos clientes. Conservar los datos nuevos incluso si el intento es inconcluso; siguiente intento usa otro lunes. Retirar trazas propias, restaurar acceso y contrastar inventarios históricos.

El resultado es satisfactorio solo si se observan carrera y unicidad, no porque el esquema declare unique. No se amplía el ensayo a una carga de rendimiento.

## B. AC-22 — Respuesta perdida después de confirmación

Acceso: A en página de edición y segunda página para lectura independiente, con política temporal autorizada si fuese necesaria. Basta un proyecto activo, un lunes nuevo y una celda. No requiere roles, nuevas asignaciones o trazas Apex.

1. Antes de crear datos, comprobar que el controlador autorizado de navegador permite interceptar una llamada de lectura existente, enviarla una vez mediante route.fetch y entregarla intacta con route.fulfill. Identificar el transporte real de Lightning por el descriptor de acción y parámetros; no asumir una URL o formato de otra sesión. Si esa capacidad no está disponible, detener antes del guardado; no instalar un proxy global ni cambiar autenticación.
2. Cargar S vacío y escribir "0,25" en P1/S. Registrar texto, borrador pendiente, revisión base "0" y payload esperado (horas "0.25"). No recargar la página de edición durante el ensayo.
3. Armar un interceptor de una sola utilización que coincida con **guardarSemana**, el lunes S, la celda y la revisión "0". Inspeccionar el lote: debe contener exactamente esa acción y ninguna otra; un lote inesperado se deja continuar sin interferir y el ensayo se marca no iniciado/inconcluso según si ya escribió.
4. Pulsar Guardar una vez. El interceptor envía realmente la petición mediante route.fetch({maxRetries: 0, maxRedirects: 0}). No hace primero abort ni cambia el payload, sesión o respuesta de Apex. Conservar solo un recibo sanitizado del envío, no cabeceras/cookies/URLs de acceso.
5. Retener la respuesta fuera del cliente. Exigir éxito HTTP, acción Lightning satisfactoria y contrato Apex ok=true con revisión "1", una línea de 15 minutos y total 15. Un HTTP 200 por sí solo no prueba commit. Desde la segunda página, leerSemana debe confirmar de forma independiente ese estado ya persistido antes de liberar el fallo. Si no se acredita, entregar la respuesta original y registrar que no se pudo simular el escenario.
6. Tras la confirmación independiente, abortar únicamente la entrega al cliente de la petición retenida con route.abort('failed'). La petición ya llegó y confirmó: no es una desconexión previa al envío. Desarmar el interceptor sin reintentar.
7. Comprobar el mensaje de resultado desconocido, el borrador y texto originales, ausencia de éxito y Guardar bloqueado hasta reconciliar. Contar llamadas reales: exactamente un guardarSemana en todo el recorrido; descartar un resultado que incluya reintento de la capa de transporte.
8. Pulsar Consultar estado actual. Comprobar comparación de valor anterior 0, solicitado 15 y actual 15; el cliente informa coincidencia sin atribuir causalidad. Adoptar el estado actual mediante la confirmación existente. Debe quedar revisión "1", 15 minutos, sin borrador y sin otra escritura.
9. Lectura final y consulta técnica: misma cabecera/línea, revisión "1", sin duplicados. Conservar datos, retirar interceptores en finally, cerrar sesión temporal y comprobar política y baseline histórico.

Evidencia concluyente: petición enviada una vez; respuesta real retenida y contrato de éxito; lectura independiente anterior al aborto; fallo visto por el cliente, borrador, comparación/adopción y ausencia de segundo guardado. Una captura de un mensaje de error o un mock Jest no basta.

[Playwright Route](https://playwright.dev/docs/api/class-route) documenta fetch, fulfill y abort. La API existe, pero **su soporte en el controlador conectado no se ha comprobado en esta entrega**. La prueba inocua de lectura es una puerta previa obligatoria; no se promete que el puente disponible admita interceptación. El procedimiento no exige modificar la aplicación.

## C. AC-23 — Lectura durante guardado

Estado tras la validación final: observador ampliado comprobado con lecturas, sin anclaje común suficiente para el orden exigido. Cero intentos y cero fixtures; máximo tres. No sustituir este criterio por ventanas HTTP. Véase [ENTREGA-V1.md](ENTREGA-V1.md#puerta-de-concurrencia-y-bloqueos-restantes).

1. Reservar S nuevo. Como A, preparar mediante el flujo normal hasta catorce celdas: dos proyectos activos × siete días pasados, 0,25 h por celda. Si son catorce, estado inicial revisión "1", 210 minutos. Confirmar ese estado completo desde dos páginas y conservar vectores de líneas, totales por día y total semanal.
2. Preparar página 1 con esas mismas celdas a 0,50 h: resultado esperado revisión "2", 420 minutos. Página 2 permanece sin borrador y ejecutará Actualizar/leerSemana. El tamaño es un conjunto funcional acotado, no un artificio para agotar CPU.
3. Con trazas activas y una barrera local, liberar Guardar y Actualizar sin esperar una respuesta. Si no se observa la intersección requerida, hasta dos intentos adicionales en semanas nuevas, sin repetir sobre datos históricos.
4. Acreditar dos transacciones solapadas y, para el caso relevante de lectura bajo escritura, consulta FOR UPDATE del guardado completada antes de la consulta bloqueante de lectura; DML/revisión del guardado dentro del intervalo en que la lectura espera, y lectura completada después. Si solo se cruzan solicitudes HTTP o la lectura terminó antes de que el guardado adquiriera la cabecera, conservar el resultado como no concluyente para este escenario.
5. Validar cada respuesta completa. Bajo el orden anterior la lectura debe devolver el estado nuevo confirmado: revisión "2", catorce líneas de 30 y total 420, con sus sumas diarias. Si se observa otro orden legítimo, un estado íntegro anterior 210/revisión "1" no es un defecto, pero no acredita la espera buscada. Nunca son aceptables revisión nueva con líneas antiguas, total mixto o truncamiento presentado como éxito.
6. CONTENCION sin estado no constituye lectura incoherente, pero tampoco satisface la lectura satisfactoria del criterio. Registrar el intento y no forzar un éxito mediante reenvíos ocultos.
7. Lectura final independiente, detalle y cabecera deben coincidir. Conservar todas las semanas/líneas nuevas, incluso en intentos no concluyentes. Retirar trazas propias y restablecer acceso; inventario histórico sin cambios.

La consulta de informe calcula sus totales de las mismas líneas y no devuelve revisión de cabecera; no sirve como sustituto de leerSemana para AC-23. Se conserva la limitación de ausencia de instantánea global del catálogo.

## D. AC-24 — Superior jerárquico fuera del ámbito

Ejecutado y demostrado el 30/11/2026, con roles y entorno restaurados: [resultado y límites](ENTREGA-V1.md#ac-24-superior-jerárquico-fuera-del-ámbito). El procedimiento se conserva como referencia; la excepción temporal está cerrada y no debe repetirse por continuidad.

Usar A como propietario y B como superior temporal. No hacen falta una cuarta identidad ni licencias nuevas. B ya puede leer catálogo por P07_Participantes y su propia semana; esa lectura es esperada y no invalida la ausencia de acceso a la semana de A.

1. Volver a verificar usuarios activos, roles nulos, pertenencias directas/transitivas, permisos efectivos (incluidos grupos de permisos y perfil), CRUD/FLS y ausencia de ViewAll/ModifyAll sobre datos P07. B debe estar fuera de P07_MiembrosAmbito y P07_CoordinacionAmbito; no añadirlo a ninguno.
2. Inventariar todos los roles, reglas de compartición y grupos que puedan referenciar roles/subordinados o todos los usuarios internos. Si una regla de P06 u otra configuración hace que insertar la rama o mover A/B afecte a P06, detener el bloque; no modificarla. Mantener desactivada la concesión jerárquica de proyecto/semana y doesIncludeBosses=false.
3. Con autorización específica, crear raíz temporal P07_EnsayoSuperior sin padre y su hijo P07_EnsayoMiembro. Verificar que no se enlazan a roles existentes. Asignar B a la raíz y A al hijo, sin modificar coordinación ni perfiles/grupos. Esperar recálculo de compartición y verificar relación padre-hijo efectiva.
4. Utilizar las semanas existentes de A (23/11, tres líneas/105; 16/11 vacía) y la de B (23/11, una línea/60), sin escribirlas. Comparar acceso previo/posterior por Id mediante UserRecordAccess y comparticiones.
5. En sesión real de B, abrir por URL estándar conocida la cabecera y detalle de A: denegación, sin datos. Abrir su propia cabecera: acceso correcto como control positivo. Consultar dedicación: solo B y 60; **esa consulta sola no prueba aislamiento jerárquico**, porque el servicio de miembro limita explícitamente por propietario incluso si existiese una compartición indebida.
6. En sesión A comprobar que su semana sigue legible. No repetir retirada del grupo de 3B ni añadir comparticiones. Guardar identidades verificadas sin secretos, configuración de roles, UserRecordAccess y resultados reales por URL.
7. En finally restaurar UserRoleId original de A y B, verificarlo, retirar hijo y luego raíz solo por los IDs creados en el bloque. Si tienen dependencias inesperadas, no forzar borrado; registrar y resolver sin tocar roles ajenos. Esperar recálculo, comprobar roles/permisos/grupos y registros P06/P07 idénticos al baseline y restaurar acceso temporal.

Referencia: [Control de acceso por jerarquía](https://help.salesforce.com/s/articleView?id=security_controlling_access_using_hierarchies.htm&language=en_US&type=0). La configuración de objetos personalizados permite excluir el acceso heredado; el procedimiento comprueba su efecto sobre registros, sin inferirlo solo de la casilla.

## Otros criterios y decisión posterior

No se justifica abrir otro bloque con la evidencia actual. AC-09 ya contiene ejecución Apex real aislada con fallo posterior a DML y restauración exacta; no se sustituye por el rechazo previo de 3B ni exige nuevos datos persistentes. AC-15 conserva la limitación estática de undelete de cabecera y no se fabrica un bypass. AC-20 conserva los límites de lector de pantalla y auditoría completa, sin convertirlos en requisito adicional.

Tras A–D se actualizará cada fila con resultados observados, errores e intentos inconclusos. Los procedimientos no garantizan observación de solapamiento. Si una puerta no se cumple, se conserva el criterio abierto. No se cierra V1 ni se autoriza una ampliación por omisión.
