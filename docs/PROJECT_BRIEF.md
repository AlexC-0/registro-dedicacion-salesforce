# Definición del proyecto

## Objetivo y estado

Registrar y consultar dedicación ficticia por persona, proyecto y día. V1 aceptada como demostración el 30/11/2026, con dos excepciones entre 25 criterios: AC-07 inconcluso y AC-23 sin ensayo concurrente. AC-22 acredita recuperación tras pérdida de respuesta y AC-24 aislamiento jerárquico. [Aceptación y límites](ACEPTACION.md).

## Reglas

- Semana de lunes a domingo; una cabecera por usuario/lunes y una línea por semana/proyecto/fecha.
- Entrada en incrementos exactos de 0,25 horas y persistencia en minutos enteros, sin redondeo silencioso.
- Máximo diario agregado de 1.440 minutos entre todos los proyectos.
- Cero o vacío elimina una celda editable; omitirla conserva su valor. La cabecera vacía conserva revisión.
- Fecha actual según Salesforce y zona del usuario; sin dedicación futura.
- Histórico inactivo visible y no editable, tampoco para eliminarlo.
- Guardado conjunto transaccional; revisión desactualizada rechaza todo el conjunto.
- Borrador conservado ante validaciones, errores y conflictos. Cerrar o recargar el navegador puede perderlo.
- Miembro limitado a lo propio; coordinación lee únicamente su ámbito y no escribe dedicación ajena.
- Consulta de solo lectura con hasta 1.000 líneas completas o error explícito; sin truncamiento ni totales parciales.

## Componentes y límites

La aplicación **Registro de dedicación** incluye **Mi dedicación**, con el componente **Dedicación semanal**, y **Consulta de dedicación**. El informe estándar **Dedicación semanal en minutos** permanece instalado, sin habilitación y con `RunReports=false`; la operación utiliza LWC y Apex.

El catálogo no se administra desde la cuadrícula. No hay estados, cierres semanales, aprobaciones, cronómetros, fichajes, nóminas, facturación, validez laboral, capacidad prevista, integraciones, programación, trabajo sin conexión, producción ni datos reales. No se presuponen licencias ni acceso a una org.

Contratos en [ARQUITECTURA.md](ARQUITECTURA.md), modelo en [MODELO_DATOS.md](MODELO_DATOS.md), permisos en [ACCESO.md](ACCESO.md) y presentación en [ENTREGA-V1.md](ENTREGA-V1.md#demostración-breve).
