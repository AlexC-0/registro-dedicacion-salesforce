# Validación funcional de la consulta

Resultado histórico del 30/11/2026 sobre `24f84c942ee178d3aa87a8489687be157c125a0d`. Las tres identidades abrieron la pestaña **Consulta de dedicación** desde la navegación de la aplicación. La identidad efectiva se contrastó en cada sesión. Trece fuentes recuperadas coincidentes; sin despliegue ni nuevas suites Jest/Apex.

| Selección | Resultado |
|---|---|
| A, 23/11 | Tres líneas propias, 105 minutos |
| A, Revisión activo | Una línea, 60 minutos |
| A, Histórico inactivo | Dos líneas, 30+15=45 minutos |
| A, 16/11 | Cero líneas/minutos; cabecera conservada, revisión 2 |
| A, intervalo 16–23/11 | Tres líneas, 105 minutos |
| B, 23/11 | Una línea propia, 60 minutos, sin A |
| Coordinación, 23/11 | Tres líneas de A, 105 minutos, sin B |

Cabeceras del 23/11: A revisión 5 y B revisión 2. Consulta sin controles de edición; no constituye una nueva prueba de escritura denegada. Cambiar filtros retiró datos previos; lunes inválido e intervalo invertido produjeron error y recuperación posterior correcta.

Teclado básico, foco, Enter, tabulación sin atrapamiento y PageDown comprobados; a 800 × 700 se alcanzó la última tabla sin desbordamiento horizontal del modo semanal. No se realizó lector de pantalla, auditoría completa o matriz de dispositivos.

Con `RunReports=false`, las tres identidades intentaron tres informes conocidos: dedicación, renovaciones y orquestación pública. Las nueve aperturas cargaron el contenedor pero terminaron sin ejecución ni datos con `sObject type 'Report' is not supported.`. No son informes ejecutados vacíos ni denegaciones deducidas de una pestaña oculta.

Se restauraron `Login As=false`, `SecuritySettings` original y sesión técnica; se cerraron las sesiones delegadas. Datos, papelera, nueve asignaciones y estado de renovaciones sin diferencias en el inventario acotado. La pluralización observada se corrigió después en [Contador de consulta](CONSULTA-CONTADOR.md). AC-22 y AC-24 se demostraron posteriormente; AC-07/23 conservan las [excepciones de aceptación](ACEPTACION.md).

[Evidencia original](evidencias/FASE-4C.json) y [fuentes históricas](STATUS.md#evidencias-históricas). No se repitió el recorrido durante la actualización local.
