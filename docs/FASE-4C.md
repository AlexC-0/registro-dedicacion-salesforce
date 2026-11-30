# Fase 4C — Comprobación funcional de la consulta

Fecha: 30/11/2026. Referencia revisada: 24f84c942ee178d3aa87a8489687be157c125a0d, rama main y árbol inicialmente limpio. Recorrido de lectura completado con las tres identidades ficticias P07 en la Developer Edition compartida, API 65.0. Fase 4 y V1 abiertas.

## Preparación

Se verificaron organización y cuenta técnica contra el registro privado. Recuperación 09Sg700000cYs89EAC: Succeeded, trece archivos coincidentes con fase 4B y fuentes locales con las mismas huellas. Sin reinstalación, despliegue ni nuevas ejecuciones Jest/Apex.

El estado previo coincide con fase 4B: nueve asignaciones explícitas, seis anteriores y tres de P07_ConsultaInforme; ninguna de P07_InformesLectura. RunReports=false efectivo, incluidos los conjuntos internos de perfil. Login As=false, tres proyectos, tres cabeceras, cuatro líneas activas y tres eliminadas.

La salida de las sesiones y la restauración estaban preparadas antes de activar el acceso temporal. Solo se cambió enableAdminLoginAsAnyUser durante el recorrido; no otros permisos, políticas, perfiles, usuarios, pertenencias, contraseñas o datos.

## Resultados por identidad

La identidad efectiva se contrastó en cada sesión. «Consulta de dedicación» se abrió desde la navegación de P07 Dedicación. Las consultas atravesaron Lightning y P07_InformeService con los permisos ordinarios; no se utilizaron resultados administrativos como demostración funcional.

| Identidad y selección | Resultado observado |
|---|---|
| A, semana del 23/11/2026 | Tres líneas y 105 minutos; solo A |
| A, proyecto activo Revisión | Una línea de 60 minutos |
| A, proyecto Histórico inactivo | Dos líneas, 30 y 15 minutos; subtotal 45, etiquetado inactivo |
| A, semana del 16/11/2026 | Cero líneas y cero minutos |
| A, intervalo 16–23/11/2026 | Tres líneas y 105 minutos; agrupación de la semana del 23 |
| B, semana del 23/11/2026 | Una línea propia y 60 minutos; sin A |
| Coordinación, semana del 23/11/2026 | Las tres líneas de A y 105 minutos; sin semana ni dedicación de B |

Detalle, subtotales y total general coinciden. Las referencias se contrastaron con los datos actuales, sin alterarlos para reproducir cifras. La cabecera vacía de A conserva revisión 2; las cabeceras de la semana del 23 conservan revisión 5 para A y 2 para B.

Coordinación no dispone de controles de edición en la consulta. Esto no constituye una nueva denegación de escritura: no se intentaron escrituras y se conserva la evidencia anterior.

## Filtros y teclado

Cambiar fecha o modo retira detalle y totales anteriores y muestra filtros pendientes. El resumen identifica el intervalo aplicado. La fecha no lunes 24/11/2026 y el intervalo invertido 23–16/11/2026 producen error sin resultados anteriores. Corregir la selección recupera tres líneas y 105 minutos.

Como A se comprobaron controles reales mediante teclado: selección semanal y por intervalo, entrada de fechas, tabulación por entradas y calendarios, Consultar con Enter y recuperación tras error. El foco pasa al mensaje y al resumen posterior, con contorno visible. La tabulación sale del componente, sin atrapamiento observado.

A 800 × 700 píxeles, los controles del modo semanal y ambas tablas caben horizontalmente. PageDown permite alcanzar la última tabla, cuyo borde inferior queda dentro de la ventana. Las dimensiones previas se restauraron.

Los filtros accionados mediante controles del DOM se distinguen del recorrido específico con eventos reales de teclado. Los intentos iniciales que no llegaron al documento no se cuentan como satisfactorios; se repitieron con la ventana visible. No se realizó auditoría completa, lector de pantalla o matriz exhaustiva de dispositivos. Volumen, respuestas fuera de orden y transporte conservan las evidencias automatizadas anteriores; no se fabricaron nuevos fallos o datos masivos.

## Informes estándar

Con cada identidad y RunReports=false se intentaron las rutas conocidas del informe P07, PendientesRenovaciones de P06 y Sample Report: Orchestration Runs.

| Identidad | P07 | P06 | Orquestación pública |
|---|---|---|---|
| A | Ejecución impedida | Ejecución impedida | Ejecución impedida |
| B | Ejecución impedida | Ejecución impedida | Ejecución impedida |
| Coordinación | Ejecución impedida | Ejecución impedida | Ejecución impedida |

En los nueve casos carga el contenedor de Análisis, pero el contenido termina en «Parece que algo ha fallado» y «sObject type 'Report' is not supported.». No se ejecuta el informe ni se muestran datos. Se conserva ese mensaje exacto, sin sustituirlo por una supuesta pantalla de «acceso denegado».

Abrir el contenedor no equivale a ejecutar el informe. Tampoco son informes ejecutados con cero filas ni denegaciones deducidas de una pestaña oculta. La comprobación se limita a esas tres rutas; no se exploraron otros informes ni se modificaron carpetas o permisos.

## Restauración y conservación

Se cerraron las sesiones de A, B y coordinación. Salesforce cerró también la sesión técnica del navegador al salir; se recuperó con la autenticación técnica local existente, sin contraseñas nuevas o comunicaciones.

La restauración del ajuste se ejecutó en una cláusula finally. La lectura posterior confirma Login As=false y SecuritySettings coincide con la referencia previa. La identidad técnica y la ausencia de sesión delegada se comprobaron de nuevo en Chrome. La excepción temporal queda cerrada.

El inventario final conserva:

- P07: tres proyectos, tres cabeceras, cuatro líneas activas y tres eliminadas; campos inventariados, SystemModstamp y revisiones sin diferencias.
- Nueve asignaciones explícitas, perfiles, usuarios, grupos y pertenencias sin cambios. RunReports=false y cero asignaciones de P07_InformesLectura.
- Informes y carpetas P07/P06 y permisos existentes sin diferencias.
- P06: 432 registros y cuatro comparticiones manuales; metadatos, usuarios, grupos, pertenencias, asignaciones e inventario Apex comprobados sin diferencias.

Sin DML de negocio ni cambios de código o metadatos de aplicación. Las 92 pruebas Jest y 26 Apex de fase 4B son antecedentes, no ejecuciones nuevas.

## Incidencia menor y pendientes

F4C-01: consultar como B el 23/11/2026 muestra «1 líneas»; se espera «1 línea». La cantidad, los 60 minutos y el aislamiento son correctos. Solo afecta a la pluralización del contador. Se recomienda una corrección de presentación acotada, no implementada en este recorrido.

Consulta y aislamiento demostrados dentro del alcance anterior. Fase 4 y V1 siguen abiertas. Permanecen concurrencia real, resultado desconocido tras confirmación, lectura concurrente coherente, superior jerárquico sin pertenencia y accesibilidad completa, además de la incidencia menor.

Evidencia sanitizada: [FASE-4C.json](evidencias/FASE-4C.json). [ACEPTACION.md](ACEPTACION.md) conserva los criterios; las evidencias anteriores permanecen intactas.
