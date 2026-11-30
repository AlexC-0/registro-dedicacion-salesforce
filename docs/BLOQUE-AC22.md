# Primer bloque de ejecución — AC-22

Ficha de preparación histórica del 30/11/2026. **Ejecutada con resultado demostrado:** [AC-22.md](AC-22.md) y [evidencia](evidencias/AC-22.json). Se conservan SEM-000003 y DED-000007; la excepción temporal está cerrada y no se autoriza repetir el recorrido. Las necesidades de autorización y los pasos siguientes describen la preparación anterior a esa ejecución. Objetivo: demostrar una respuesta de guardado perdida después de commit, con borrador conservado y reconciliación sin otro guardado. Se selecciona primero por ser un recorrido acotado de una celda, sin roles ni necesidad de lograr solapamiento.

## Alcance listo para iniciar

Aplicar el [procedimiento B](ENSAYOS-PENDIENTES.md#b-ac-22--respuesta-perdida-después-de-confirmación) completo. Base documental: revisión F4C-01 sobre c454daa9418f69e4e46b47546ea9d98a4ea43709; al comenzar, identificar HEAD/diff actuales y conservar cambios posteriores. Destino exclusivo de las operaciones: alias p06-renovaciones-dev, Developer Edition compartida, API 65.0, organización/cuenta técnica contrastadas con registro privado.

Usar únicamente la identidad ficticia A, dos pestañas de esa misma identidad, un proyecto activo accesible y una semana pasada ausente. No reutilizar las semanas históricas. Un único guardado de 0,25 h en una celda debe crear una cabecera y una línea, revisión "1", 15 minutos. Las claves las calcula el servicio.

## Decisión de acceso previa

La ejecución precisa autorización para ese guardado persistente, la interceptación local acotada y la conservación de su fixture. Si no hay sesión legítima autónoma de A, necesita además autorización nueva y específica para enableAdminLoginAsAnyUser temporal, exclusivamente para entrar como A y restaurarlo al terminar. La excepción de 4C está cerrada. No se requieren usuarios, contraseñas, correos, API para A, roles, trazas Apex, grants o RunReports.

La autorización debe abarcar la salida protegida y la verificación de restauración. Esta ficha no activa esos permisos y no autoriza los otros bloques.

## Secuencia y puertas de control

1. Inventariar estado P07/P06, permisos y SecuritySettings; verificar identidad técnica, instalación y Login As=false. Preparar restauración antes de abrir la sesión de A.
2. Verificar identidad funcional en ambas páginas. Probar interceptación transparente de una lectura mediante fetch/fulfill. Si el controlador no la admite, terminar sin escribir y dejar AC-22 pendiente con diagnóstico privado.
3. Resolver proyecto y lunes ausente con leerSemana; registrar estado vacío, revisión "0", hoy y celda editable. Preparar el borrador "0,25" sin guardarlo.
4. Instalar interceptor de una sola acción guardarSemana, revisión/lunes/celda exactos. Enviar una vez, sin reintentos ni redirecciones automáticas. Un lote inesperado no se modifica; si ya se confirmó, conservarlo y finalizar el intento como inconcluso, sin repetir a ciegas.
5. Retener la respuesta, comprobar contrato ok=true/revisión "1"/15 minutos y corroborar desde la segunda página el estado persistido. Solo entonces abortar su entrega al cliente original. Si falta confirmación, entregar intacta la respuesta recibida y documentar que no se demostró el caso.
6. Observar incertidumbre, texto y borrador conservados, sin éxito ni guardado habilitado antes de reconciliar. Consultar estado actual, contrastar la coincidencia y adoptar con confirmación. Contar exactamente un guardarSemana en todo el recorrido.
7. Contrastar cabecera/línea/revisión final. Retirar interceptores en finally, cerrar sesión delegada si se utilizó, restaurar Login As=false y SecuritySettings, verificar identidad técnica y conservar datos nuevos.
8. Comparar todos los registros históricos, revisiones, papelera, permisos y P06 con baseline. Documentar la única cabecera/línea nueva por separado. No borrar fixture ni evidencias.

## Evidencia y criterio de salida

Entregar recibos sanitizados de petición, respuesta retenida, lectura independiente anterior al aborto, incertidumbre, comparación y adopción; identificación del bundle/backend instalado y de los registros ficticios nuevos sin secretos; conteo de guardados y conservación/restauración.

Satisfactorio: commit probado antes de la pérdida, borrador conservado, reconciliación real y cero guardados adicionales. Inconcluso: bloqueo antes de enviar, soporte de interceptación ausente, lote ambiguo, respuesta sin commit probado, reintento de transporte o evidencia insuficiente. Un defecto observado se registra sin ampliar el alcance ni corregir producto automáticamente.

No ejecutar los bloques AC-07/23/24, no repetir fase 4C, no habilitar informes estándar y no cerrar fase 4 ni V1. Si falta acceso, solicitar conjuntamente solo la intervención específica indicada arriba, conservando la preparación independiente.
