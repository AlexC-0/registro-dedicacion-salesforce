# Diagnóstico temporal de creación concurrente

Análisis local del 30/11/2026 sobre `865cfba26be517278be289370ae144f0e8d9c97d`: controlador, recibos, ocho logs existentes y servicio. Sin conexión remota, nuevas trazas, guardados, despliegues o suites.

No se encontró espera del primer resultado antes de invocar la segunda continuación. La causa de la diferencia de ejecución sigue sin determinarse. El guardado perdedor encontró una fila y salió por revisión antes de bloquear proyectos o producir DML; su bloqueo explícito de proyecto no explica una espera previa a esa consulta. No se descartan bloqueos internos no observados.

Los logs usan orígenes relativos por petición y `StartTime` solo aportó segundos útiles en la muestra. Se precisaron prefijos omitidos y el carácter no calibrado de la incertidumbre previa. No se omitieron consultas iniciales ni límites DML en la selección original. No hay un anclaje común fiable ni carrera acreditada; no inventar una cota de error ni equiparar HTTP con ejecución Apex.

El diagnóstico propuso un observador local mejorado con dos lecturas inocuas. Esa comprobación **se ejecutó posteriormente** en la [validación final](ENTREGA-V1.md#puerta-de-concurrencia-y-bloqueos-restantes), sin resolver la observación temporal. No tratarla como pendiente de su primera ejecución ni repetirla sin un método nuevo justificado.

AC-07 sigue inconcluso: un intento consumido de tres, máximo dos restantes. AC-23: cero de tres, sin fixtures concurrentes. La aceptación de V1 conserva ambas excepciones y no habilita ensayos.

[Evidencia de diagnóstico](evidencias/AC-07-DIAGNOSTICO.json), [evidencia original intacta](evidencias/AC-07.json) y [fuentes para reproducción](STATUS.md#evidencias-históricas). El JSON de diagnóstico conserva las huellas del controlador y de la evidencia previa sin sustituirlos.
