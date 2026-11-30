# Entrega y cierre V1

## Estado y contenido

**V1 aceptada y cerrada como proyecto de demostración con excepciones documentadas de validación en AC-07 y AC-23. Las evidencias existentes se conservan y ambos escenarios siguen pendientes de demostración concurrente. No se declara aptitud productiva.**

Decisión del 30/11/2026 sobre la referencia revisada **4ce2c9e87fe85c6bdb49d1306a9879b82c9422af**. Esta referencia identifica la entrega técnica revisada, no el posterior commit documental de cierre. Las dos excepciones dejan de bloquear la aceptación de V1; no son pruebas superadas, funcionalidades eliminadas ni garantías verificadas. El cierre de versión no completa los ensayos pendientes de fase 4. Los demás criterios mantienen sus evidencias y límites en la [matriz de 25 criterios](ACEPTACION.md).

Este cierre es exclusivamente documental: sin conexión a Salesforce, nuevos ensayos, despliegues ni modificaciones de producto. Los resultados de la validación previa se conservan a continuación y en el [JSON histórico](evidencias/VALIDACION-FINAL.json), cuyo estado de aceptación abierta corresponde a aquel corte.

La aplicación instalada incluye modelo privado, minutos enteros, cuadrícula semanal con borrador, guardado transaccional, revisión optimista, defensas de identidad/unicidad y consulta operativa por ámbito. La consulta propia sustituye la habilitación del informe estándar, que permanece instalado sin asignaciones de ejecución y con RunReports=false.

La entrega incluye instrucciones de [instalación](INSTALACION.md), guion de demostración, evidencia enlazada y material técnico para presentar la versión terminada dentro del alcance aceptado. La instalación limpia no se ha ejecutado y la aceptación no equivale a habilitación productiva.

## Antecedente: validación ejecutada antes del cierre

La validación siguiente se realizó el 30/11/2026 sobre ebe9a62d8342f797fd249fb22dff5777632f2a05 y quedó documentada en la referencia revisada para la aceptación. Los apartados hasta Conservación y restauración describen esas operaciones anteriores; no se repitieron durante el cierre documental.

Se verificaron carpeta, main, remoto, árbol limpio y referencia. Organización y cuenta técnica se contrastaron con el registro privado: Developer Edition compartida con P06, destino explícito p06-renovaciones-dev, API 65.0.

Recuperación 09Sg700000cay9REAQ: Succeeded. Dieciocho archivos del servicio, consulta, dos defensas y dos LWC coinciden con las fuentes locales. Se normalizaron finales de línea y salto final; P07_InformeService.cls-meta.xml solo requirió además normalizar espacios entre etiquetas XML. Las huellas constan en el JSON. La conversión local del paquete completo terminó correctamente; no constituye compilación remota ni instalación limpia.

| Bloque | Operación y resultado | Límite |
|---|---|---|
| AC-24 | Dos roles aislados; B superior de A. Sesiones reales por URL, consulta propia, UserRecordAccess y comparticiones concordantes. Restauración completa. | Demostrado para las identidades, registros y superficies indicados. |
| AC-07 | Observador local ampliado comprobado con lecturas; no habilitó un ensayo con prueba temporal suficiente. | Sigue inconcluso; un intento histórico de tres, cero nuevos, máximo dos restantes. |
| AC-23 | Misma puerta temporal insuficiente para probar el orden de bloqueo, escritura y lectura. | Sin intentos de escritura/lectura concurrente ni fixtures nuevos; máximo tres todavía sin consumir. |

No se detectaron defectos reproducibles de producto. No se modificaron código, contratos, metadatos de aplicación ni permisos funcionales; no se ejecutaron despliegues o nuevas suites Jest/Apex. Se reutilizan las pruebas aplicables: 92/92 Jest y 26/26 Apex en la fase 4B, más 35/35 Jest de la consulta en la corrección F4C-01. Son resultados históricos, no ejecuciones de esta entrega. Las comprobaciones nuevas son funcionales de jerarquía, observación de lecturas, contraste de fuentes, conversión local e integridad/restauración.

## AC-24: superior jerárquico fuera del ámbito

Antes de actuar se comprobaron permisos de A/B, ausencia de grupos de permisos asignados y de ViewAllData/ModifyAllData o ViewAllRecords/ModifyAllRecords sobre P07. B permanece fuera de los grupos de titulares y coordinación. La pantalla de colaboración muestra jerarquía desactivada en proyecto y semana; el detalle hereda de la semana. Se revisaron veinte roles y las reglas de 213 objetos. Las reglas efectivas de P06/P07 utilizan grupos existentes con pertenencias directas; A/B no poseen registros del inventario P06.

Se creó P07_EnsayoSuperior sin padre y P07_EnsayoMiembro como hijo, asignando únicamente B a la raíz y A al hijo. La rama no se enlazó a roles existentes. La primera creación con acceso None a oportunidades fue rechazada por estar por debajo del valor global existente; se usó Edit en los parámetros del rol propio conforme a esos valores. No se cambió la configuración global, el perfil ni las concesiones funcionales. El rechazo se conserva como incidencia de preparación, no como defecto de la aplicación.

Tras la asignación se verificó la relación y se repitió la lectura de acceso antes y durante las sesiones, con resultados estables. A podía leer nueve registros propios del inventario; B, sus dos. Ninguno obtuvo edición directa. La verificación del recálculo se basa en esas lecturas estables y las sesiones posteriores, no en un job administrativo identificado.

| Sesión real | Ruta o consulta | Resultado |
|---|---|---|
| B superior | Cabecera A: SEM-000000, a06g700000P3S4bAAF | Registro no visible; mensaje estándar de registro no encontrado. |
| B superior | Detalle A: DED-000002, a04g7000005DPKJAA4 | Registro no visible; mismo mensaje. |
| B superior | Cabecera propia: SEM-000002, a06g700000P3Ka8AAF | Visible. |
| B superior | Detalle propio: DED-000006, a04g7000005DQ3RAAW | Visible; 23/11 y 60 minutos. |
| B superior | Consulta del 23/11 | Solo B: una línea, 60 minutos, sin controles de edición. |
| A subordinado | Cabecera SEM-000000 y detalle DED-000002 | Ambos visibles con identidad A verificada. |

Los registros denegados seguían presentes en los inventarios y fueron accesibles para A; no se interpretó la ausencia de datos como un borrado. La consulta filtrada por propietario se usó como control adicional, no como única prueba jerárquica. Se restauraron UserRoleId originales nulos y se retiraron hijo y raíz por sus identificadores propios. No quedaron roles temporales ni dependencias nuevas; grupos y comparticiones coinciden con el inicio.

## Puerta de concurrencia y bloqueos restantes

Se implementaron marcas por invocación y resolución de route.continue, recepción/decodificación y tiempos request.timing. El contexto no ofrece el reloj monotónico de Node y deniega la sesión CDP adicional; se conservaron esos diagnósticos en privado y se usaron las capacidades disponibles, sin modificar producto. No se presentan como fallos de P07.

El par controlado de leerSemana utilizó dos pestañas reales de A y la semana ausente del 26/10/2026. Cada pestaña emitió una lectura y ninguna escritura. Ambas respuestas fueron correctas: inexistente, revisión "0", cero entradas y cero minutos. Las dos continuaciones se invocaron con un milisegundo de separación en el reloj local y terminaron aproximadamente 13–14 ms después de la barrera, antes de ambas respuestas. El reloj local y los tiempos HTTP no se igualan al reloj de Salesforce.

| Lectura | Correlación del servidor | Log | StartTime UTC | Duración |
|---|---|---|---|---:|
| Pestaña 1 | TID:231921900007b769c0 | 07Lg700000FAFOYEA5 | 17:17:26.000 | 95 ms |
| Pestaña 2 | TID:2037460000001f6fc5 | 07Lg700000FA5FWEA1 | 17:17:27.000 | 242 ms |

Los logs identifican leerSemana y consultas de cabecera con cero filas. Conservan prefijos repetidos mientras crece el contador relativo, y StartTime no aporta una fracción útil en estas respuestas. La documentación distingue hora del evento y contador desde cada petición, sin aportar una calibración que resuelva esta muestra: [estructura del log](https://developer.salesforce.com/docs/platform/apex-dev/references/apex-dev/apex-debugging-debug-log.html). No se inventa una cota de error ni se equiparan ventanas HTTP superpuestas con concurrencia Apex.

**Falta un instrumento o evidencia de servidor que sitúe los eventos de ambas transacciones sobre un origen común con precisión y error verificables.** Para AC-07 debe demostrar además las dos lecturas vacías antes de la inserción ganadora; para AC-23, el bloqueo adquirido por el guardado, la espera de la lectura y el DML/revisión dentro de esa espera. Las herramientas comprobadas no aportan esa evidencia. No se iniciaron nuevos guardados ni se encadenaron diagnósticos equivalentes. El recurso necesario es resolver esa observación, no añadir lógica, pausas, privilegios o pruebas ficticias. Los criterios permanecen intactos.

## Conservación y restauración

Línea base y estado final coincidentes: tres proyectos, cinco cabeceras, seis líneas activas y tres eliminadas. Cero registros de negocio nuevos. Se conservan SEM-000004/DED-000008 del 02/11 con revisión 1/30 minutos, SEM-000003/DED-000007 del 09/11 con revisión 1/15 minutos y las semanas anteriores del 16 y 23/11, incluidas marcas de modificación y papelera.

P06 conserva 432 registros y cuatro comparticiones manuales, sus permisos y configuración relevante, sin diferencias en el inventario. No se ejecutaron pruebas P06. Los veinte roles, sesenta grupos y veintiuna pertenencias globales revisados vuelven al estado inicial. P07 mantiene nueve asignaciones explícitas y RunReports=false; informe, carpeta, perfil y permisos sin diferencias.

Login As=false, SecuritySettings original, sesión técnica recuperada y verificada. Traza y nivel propios retirados, diagnóstico anterior conservado. Interceptores, observadores y pestaña auxiliar retirados; sesiones delegadas cerradas. Las excepciones temporales de este bloque están cerradas. Capacidad final: Salesforce 4/4 utilizadas y Platform 3/6; no se crearon identidades o licencias.

## Continuidad futura

Se mantiene prevista una evolución posterior de V1, sin fecha ni autorización para iniciarla. Los límites aceptados no constituyen tareas automáticas ni reactivan accesos o excepciones temporales.

La prioridad inicial será encontrar y ejecutar un método válido de comprobación concurrente para AC-07 y AC-23. Antes de nuevos ensayos, contrastar el método con las limitaciones ya identificadas, conservar el historial de intentos y corregir defectos únicamente si aparecen, verificando las correcciones. Cada limitación se retirará solo cuando exista evidencia suficiente del resultado exigido; el cierre documental no proporciona esa evidencia.

Punto de partida para el futuro alcance:

- [Procedimientos A y C y sus precondiciones](ENSAYOS-PENDIENTES.md): AC-07 conserva un intento consumido de tres, con máximo dos restantes del límite anterior; AC-23, cero de tres. Estos contadores no autorizan nuevas ejecuciones.
- [Primer intento AC-07](AC-07.md), [diagnóstico acotado](AC-07-DIAGNOSTICO.md) y [evidencia de diagnóstico](evidencias/AC-07-DIAGNOSTICO.json): resultados, correlación y límites del anclaje temporal.
- [Comprobación posterior del observador](#puerta-de-concurrencia-y-bloqueos-restantes) y [evidencia final](evidencias/VALIDACION-FINAL.json): el par de lecturas ya se ejecutó sin conseguir prueba temporal suficiente. No volver a tratar esa propuesta como pendiente de su primera ejecución ni repetir diagnósticos equivalentes sin un método nuevo justificado.
- [Matriz vigente](ACEPTACION.md), [inventario y restauración](#conservación-y-restauración) y [entorno](ENVIRONMENT.md): conservar datos, revisiones, papelera, permisos y evidencias anteriores.

Las ampliaciones posteriores quedan pendientes de definición de necesidades y alcance. No se incorporan ahora funcionalidades, tecnologías ni compromisos adicionales.

## Demostración breve

Guion de presentación de V1 terminada como demostración con dos excepciones de validación. Su conservación no autoriza ejecutar una nueva sesión o ensayo. Duración orientativa: 8–10 minutos. Una futura ejecución requiere un alcance autorizado y sesiones legítimas de miembro y coordinación; una sesión técnica no sustituye sus permisos. Las evidencias de los pasos 3–5 ya existen y pueden presentarse sin repetir ensayos ni alterar el histórico.

1. **Registro semanal y borrador.** Mostrar Mi dedicación, seleccionar semana, incorporar un proyecto activo e introducir 0,25 h. Explicar texto de edición, pendiente, total provisional y conversión a 15 minutos. En el entorno conservado, usar una edición sin guardar y descartarla explícitamente. Para demostrar un guardado nuevo, reservar antes otra semana con datos ficticios autorizados; no reutilizar como fixture el histórico protegido.
2. **Consulta.** Mostrar el 23/11: A y coordinación dentro del ámbito, tres líneas y 105 minutos; B, una línea propia y 60. Señalar los 45 minutos históricos de proyecto inactivo y la ausencia de edición en consulta. Evidencia: [fase 4C](FASE-4C.md); el control de B se repitió en AC-24.
3. **Permisos.** Contrastar cabecera/detalle propios y ajenos. Mostrar los resultados de AC-24 de esta entrega: ser superior no concede lectura de la semana de A. No volver a activar roles para una presentación ordinaria.
4. **Conflicto de revisión.** Recorrer la [evidencia AC-07](AC-07.md): una pantalla antigua conserva 0,25 h y requiere revisar el estado actual, sin sobrescribir el guardado confirmado. No presentarlo como carrera de creación demostrada. Explicar selección explícita de cambios que se desea conservar antes de otro guardado.
5. **Respuesta perdida.** Presentar [AC-22](AC-22.md): un único guardado confirmado, lectura independiente antes de impedir la respuesta, borrador conservado, comparación 0/15/15 y adopción sin repetir la escritura. Es un ensayo real anterior; no simular una desconexión en vivo ni prometer persistencia del borrador al cerrar el navegador.
6. **Límites.** Mostrar AC-07/23 pendientes de demostración concurrente y aceptados como excepciones del cierre. Distinguir pruebas aisladas, sesiones funcionales, configuración y evidencia concurrente. El guion no afirma que esos pendientes estén resueltos.

## Descripción para portfolio

Aplicación Salesforce de demostración para registrar dedicación semanal por proyecto y consultar resultados por ámbito. Combina dos componentes Lightning Web Components, servicios Apex, modelo privado con detalle dependiente y permisos específicos. El guardado valida horas en cuartos, persiste minutos enteros, protege identidad y revisión y conserva el borrador ante errores. Incluye consulta operativa, pruebas automatizadas y evidencias funcionales de aislamiento y recuperación tras pérdida de respuesta. V1 terminada y aceptada como demostración con dos excepciones de validación: creación simultánea de una semana (AC-07) y lectura durante un guardado concurrente (AC-23) todavía sin demostración concluyente. Sin uso productivo ni datos reales; no se declara validación concurrente completa ni aptitud productiva.

## Puntos técnicos para entrevista

- **Modelo y acceso:** cabecera por usuario/lunes y detalle por semana/proyecto/fecha; claves canónicas y revisión protegidas; Private, detalle heredado y jerarquía desactivada. Explicar por qué una consulta filtrada no sustituye una denegación por URL y UserRecordAccess.
- **Transacción:** permisos y esquema comprobados, lecturas en USER_MODE, bloqueo de cabecera/proyectos, savepoint y DML acotado con defensas. Explicar los límites de una fila aún inexistente y por qué la unicidad declarada no prueba una carrera observada.
- **Cliente:** separar texto decimal, borrador y estado confirmado; revisión como texto, respuestas fuera de orden y descarte explícito. La corrección de actualización fallida tiene regresiones previas al arreglo; no se atribuye nueva ejecución a esta entrega.
- **Resultado desconocido:** una respuesta perdida no implica rollback. AC-22 demuestra reconciliación mediante lectura y decisión explícita, sin reenviar ciegamente ni atribuir causalidad a una coincidencia de valores.
- **Consulta y permisos:** servicio de solo lectura por ámbito, máximo 1.000 líneas con error explícito al superar el límite. RunReports se retiró por acceso adicional a informes públicos; la consulta propia resuelve ese alcance sin modificar carpetas ajenas.
- **Evidencia:** diferenciar Jest, Apex aislado, compilación/despliegue, sesiones y concurrencia real. Señalar límites de accesibilidad completa, instalación limpia, rendimiento y los dos criterios abiertos; no afirmar cobertura productiva o escalabilidad medida.

## Antecedente: propuesta de entrega anterior

El estado de esta propuesta precede a la decisión aprobada en Estado y contenido. Se conserva como antecedente de la revisión técnica:

El trabajo viable de este bloque está ejecutado y la documentación está preparada para revisión. La validación técnica de fase 4 y la aceptación V1 siguen abiertas exclusivamente por la evidencia concurrente comprometida en AC-07/23, además de los límites de cobertura ya declarados que no son criterios nuevos. No se crean publicaciones, etiquetas ni releases. Una revisión final puede evaluar esta entrega, pero no convertir los dos criterios pendientes en aprobados sin evidencia o una decisión de alcance expresa y separada.

La revisión final de los diez archivos afectados no encontró atribuciones impropias, patrones de secretos, caracteres de sustitución o enlaces locales rotos. Diecisiete archivos históricos y dieciocho fuentes permanecen intactos; la matriz conserva 25 criterios. El paquete convertido contiene 64 miembros y no incluye roles, usuarios, diagnóstico temporal, SecuritySettings ni componentes P06.
