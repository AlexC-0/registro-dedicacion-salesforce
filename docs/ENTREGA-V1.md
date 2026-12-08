# Entrega y cierre V1

## Estado y contenido

V1 aceptada como demostración el **30/11/2026** sobre `4ce2c9e87fe85c6bdb49d1306a9879b82c9422af`. La [matriz de 25 criterios](ACEPTACION.md) mantiene **dos excepciones de validación**: AC-07 inconcluso y AC-23 sin ensayo concurrente. No se consideran superados ni se declara aptitud productiva. El cierre documental no completa esos ensayos.

Incluye modelo privado, guardado transaccional, revisión optimista, cuadrícula con borrador y consulta operativa por ámbito. El informe estándar queda instalado sin habilitación y con `RunReports=false`. Instalación limpia, rendimiento, lector de pantalla y auditoría completa no se han acreditado.

## Validación previa

La validación del 30/11/2026 sobre `ebe9a62d8342f797fd249fb22dff5777632f2a05` recuperó dieciocho fuentes coincidentes y convirtió localmente el paquete completo. No hubo nuevos despliegues ni suites Apex/Jest. El [JSON final](evidencias/VALIDACION-FINAL.json) conserva el estado de aceptación abierta de aquel corte; sus bytes no se actualizan con decisiones posteriores.

## AC-24: superior jerárquico fuera del ámbito

B fue superior temporal de A en dos roles aislados. Por URL no pudo leer cabecera ni detalle de A, pero sí sus controles propios; su consulta obtuvo una línea y 60 minutos. A conservó acceso a sus registros. `UserRecordAccess` y comparticiones concordaron. La ausencia no se interpretó como borrado. Se restauraron los roles originales nulos y se retiraron los temporales. La evidencia cubre esas identidades y superficies, no todas las jerarquías posibles.

## Puerta de concurrencia y bloqueos restantes

El observador ampliado ejecutó dos lecturas inocuas de una semana ausente, correlacionadas con logs y tiempos de transporte. No consiguió un origen temporal común del servidor con precisión e incertidumbre verificables. El cruce HTTP no acredita concurrencia Apex. No se iniciaron guardados nuevos.

AC-07 conserva **un intento total de tres, cero nuevos y máximo dos restantes**; AC-23, **cero de tres**, detenido antes de crear fixtures. [Intento](AC-07.md), [diagnóstico](AC-07-DIAGNOSTICO.md) y [procedimientos pendientes](ENSAYOS-PENDIENTES.md).

## Conservación y restauración

Último inventario: tres proyectos, cinco cabeceras, seis líneas activas y tres eliminadas; cero registros de negocio nuevos en la validación final. Se conservan el 02/11 con revisión 1/30 minutos, el 09/11 con revisión 1/15 y las semanas del 16 y 23/11. Renovaciones conserva 432 registros y cuatro comparticiones manuales en el contraste acotado.

Nueve asignaciones explícitas, `RunReports=false`, grupos y pertenencias conservados; roles originales, `Login As=false`, `SecuritySettings` original y diagnóstico previo restaurados. Sesiones delegadas e interceptores retirados. No se ha repetido ese inventario remotamente durante el mantenimiento editorial.

## Demostración breve

Guion de 8–10 minutos para presentar evidencia existente. No autoriza nuevas sesiones, guardados, accesos temporales o cambios de roles.

1. **Registro:** mostrar **Registro de dedicación → Mi dedicación**, el componente **Dedicación semanal**, lunes–domingo y 0,25 h equivalentes a 15 minutos. Explicar borrador y total provisional; cualquier nueva edición o guardado requiere un alcance autorizado.
2. **Consulta:** presentar A/coordinación con tres líneas y 105 minutos; B con una y 60. Histórico inactivo: 45 minutos. La cuadrícula propia de coordinación no representa la dedicación de A.
3. **Aislamiento:** mostrar la evidencia AC-24 de denegación por URL al superior fuera del ámbito, junto a controles propios y `UserRecordAccess`.
4. **Revisión:** presentar el conflicto real de AC-07 con borrador conservado; no calificarlo como carrera de creación demostrada.
5. **Respuesta perdida:** presentar AC-22: un guardado confirmado, lectura independiente antes de impedir la respuesta, comparación 0/15/15 y adopción sin otra escritura.
6. **Límites:** explicar las dos excepciones concurrentes, los niveles de evidencia y las limitaciones de accesibilidad e instalación limpia.

## Descripción para portfolio

Aplicación Salesforce de demostración para registrar dedicación semanal por proyecto y consultar resultados por ámbito. Dos LWC y servicios Apex con minutos enteros, guardado transaccional, control de revisión, borrador y permisos específicos. V1 aceptada con dos excepciones concurrentes pendientes; incluye evidencias de aislamiento y recuperación tras pérdida de respuesta, sin datos reales ni aptitud productiva declarada.

## Continuidad futura

Sin fecha ni autorización de inicio. Resolver primero un método temporal válido para AC-07/23, conservar contadores y evidencias y corregir defectos solo si aparecen. Retirar cada limitación únicamente con evidencia suficiente. No reactivar autorizaciones históricas ni introducir pausas o lógica de producto para fabricar concurrencia.
