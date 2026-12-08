# Ensayos concurrentes pendientes

V1 aceptada como demostración con dos excepciones de validación. Los procedimientos no autorizan nuevas sesiones, guardados, trazas, fixtures o cambios de configuración. AC-22 y AC-24 ya están demostrados y restaurados; no repetirlos por continuidad.

## Necesidades de acceso y autorizaciones futuras agrupadas

Un nuevo alcance debe identificar org y cuenta técnica contra el registro privado, sesiones funcionales legítimas, datos ficticios nuevos, instrumentación y restauración. Mantener API 65.0, destino explícito e inventarios antes/después de datos, papelera, revisión, permisos, roles, grupos y configuración. No reactivar Login As por herencia de autorizaciones cerradas ni tocar diagnósticos ajenos.

Preservar tres proyectos, cinco cabeceras, seis líneas activas y tres eliminadas del inventario final, incluidas semanas del 02, 09, 16 y 23/11. Renovaciones conserva 432 registros y cuatro comparticiones manuales. Un fixture nuevo nunca reutiliza ni altera esos registros.

## Puerta temporal común

Exigir eventos de ambas transacciones sobre un origen temporal de servidor común con precisión e incertidumbre verificables. Dos clics cercanos, ventanas HTTP superpuestas o revisión antigua no bastan. El observador ampliado ya ejecutó dos lecturas correlacionadas sin superar esta puerta; no repetir diagnósticos equivalentes sin método nuevo.

No introducir pausas, privilegios o lógica de producto para fabricar concurrencia. No usar el punto de fallo exclusivo de tests. Si Lightning agrupa o serializa llamadas, o el tiempo sigue ambiguo, el resultado es inconcluso. Conservar fallos y detener al alcanzar el límite o carecer de evidencia suficiente.

## Creación simultánea — AC-07

**Un intento consumido de tres, máximo dos restantes.** Seleccionar otra semana pasada ausente para A y dos pestañas con lectura vacía/revisión `"0"`. Un guardado por pestaña, proyectos distintos, 15 y 30 minutos, barrera local sin esperar la primera respuesta.

Exigir dos consultas iniciales vacías antes de la inserción ganadora y solapamiento superior a la incertidumbre. Un éxito y `CONFLICTO_CREACION`/`CONTENCION`, una cabecera revisión 1 y una línea de 15 o 30 minutos; perdedor sin efectos ni reenvíos, con borrador conservado. Una consulta con una fila o tiempos ambiguos no demuestra la carrera. [Intento histórico](AC-07.md) y [diagnóstico](AC-07-DIAGNOSTICO.md).

## Lectura durante guardado — AC-23

**Cero intentos de tres; detenido antes de crear fixtures.** Con cabecera existente nueva y autorizada, solapar un guardado y `leerSemana`. Acreditar bloqueo adquirido por guardado, espera de lectura, DML e incremento de revisión dentro de la espera. La respuesta de lectura debe contener revisión, líneas y total del mismo estado confirmado, sin mezcla ni resultado parcial. Un contraste secuencial no satisface el criterio.

## Resultados ya demostrados

[AC-22](AC-22.md): un guardado confirmado, respuesta perdida y adopción sin otra escritura. [AC-24](ENTREGA-V1.md#ac-24-superior-jerárquico-fuera-del-ámbito): superior fuera del ámbito sin lectura ajena, controles propios visibles y roles restaurados. [Matriz de 25 criterios](ACEPTACION.md) y [evidencias originales](STATUS.md#evidencias-históricas).
