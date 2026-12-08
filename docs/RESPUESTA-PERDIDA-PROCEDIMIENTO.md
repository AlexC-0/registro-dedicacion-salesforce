# Procedimiento histórico de respuesta perdida

AC-22 ya está [demostrado](AC-22.md). Este documento conserva las condiciones del ensayo; no autoriza repetirlo ni reactivar accesos temporales.

1. Con alcance específico, identificar sesión legítima de A, semana pasada ausente, proyecto activo accesible y lectura vacía con revisión `"0"`. Inventariar estado y preservar histórico.
2. Preparar dos pestañas de A. Retener la respuesta de un único guardado autorizado de 0,25 h; no introducir pausas en Apex ni manipular claves.
3. Mientras la respuesta siga retenida, confirmar por lectura independiente revisión `"1"`, 15 minutos y persistencia de cabecera/detalle. Si falta esa prueba, no afirmar pérdida después de commit.
4. Impedir solo esa entrega. Verificar borrador e incertidumbre, Guardar bloqueado y ausencia de éxito falso. Consultar y comparar 0/15/15; adoptar el estado actual con confirmación, sin segundo guardado.
5. Conservar los registros y evidencias; retirar interceptores, cerrar sesión delegada y restaurar/verificar configuración y sesión técnica aun ante fallo.

Resultado real: `SEM-000003` y `DED-000007`, un guardado total, sin reenvío. No prueba caída completa de red, creación simultánea o lectura durante escritura. [Evidencia](evidencias/AC-22.json), [procedimientos pendientes](ENSAYOS-PENDIENTES.md) y [fuente histórica](STATUS.md#evidencias-históricas).
