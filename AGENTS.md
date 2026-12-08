# Registro de dedicación

## Estado y alcance

V1 aceptada como demostración el 30/11/2026 sobre `4ce2c9e87fe85c6bdb49d1306a9879b82c9422af`. Los 25 criterios conservan dos excepciones de validación: AC-07 inconcluso y AC-23 sin ensayo concurrente. AC-22 y AC-24 están demostrados con sus límites. No declarar aptitud productiva. Véanse [entrega](docs/ENTREGA-V1.md), [aceptación](docs/ACEPTACION.md) y [evidencias](docs/STATUS.md#evidencias-históricas).

El mantenimiento editorial y sus comprobaciones son locales. No acceder a Salesforce, desplegar, ejecutar Apex o demostraciones, ni modificar datos, permisos, asignaciones o configuración de la org compartida con renovaciones. Las autorizaciones históricas y sus accesos temporales están cerrados. No ejecutar staging, commits, push, etiquetas, releases ni operaciones equivalentes.

## Trabajo en el repositorio

Consultar README.md, docs/PROJECT_BRIEF.md, docs/STATUS.md y docs/ENVIRONMENT.md. Antes de editar, comprobar raíz, rama, remotos y estado Git; conservar cambios locales. Consultar docs/MODELO_DATOS.md y docs/ACCESO.md antes de cualquier nuevo alcance sobre modelo o permisos. No usar otros proyectos como material de implementación ni modificar herramientas globales.

Las etiquetas públicas usan nombres del dominio. Conservar los identificadores API instalados, los contratos y los miembros de los manifiestos. Los 13 JSON de docs/evidencias conservan rutas y bytes; sus huellas y referencias históricas no se reescriben para adaptarlas a etiquetas actuales.

## Contratos e invariantes

Conservar `leerSemana(String inicioSemana)`, `guardarSemana(String peticionJson)` y `consultar(String peticionJson)`, campos, respuestas y códigos de error. Mantener lunes a domingo, incrementos de 0,25 horas, minutos enteros, unicidad canónica, máximo diario agregado, guardado transaccional, rollback y revisión como texto. El servidor obtiene la identidad; no confía en usuario, propietario, claves ni nueva revisión suministrados por el cliente.

El miembro registra y consulta lo propio. Coordinación consulta solo su ámbito y no edita dedicación ajena. Preservar el borrador ante errores y conflictos y exigir decisiones explícitas ante incertidumbre. Mantener 1.000 líneas completas como límite de consulta y `RunReports=false`; el informe estándar sigue instalado y la consulta operativa utiliza LWC/Apex.

AC-07 conserva un intento consumido de tres, con máximo dos restantes. AC-23 conserva cero intentos de tres, detenido antes de crear fixtures. No reiniciar contadores ni atribuir concurrencia Apex al cruce HTTP. Cualquier ensayo nuevo requiere alcance explícito y evidencia temporal suficiente.

## Comprobaciones y documentación

Node >=22: `npm ci` y `npm run test:unit`. En Linux, usar una ruta fuera de `/tmp`. Distinguir revisión estática, conversión local, Jest, Apex histórico y sesiones funcionales; no presentar una conversión como compilación remota. Comprobar XML, referencias, manifiestos, enlaces, anclas, integridad histórica y `git diff --check` según el cambio.

Castellano técnico, directo y neutral. Documentar comportamiento, decisiones, comprobaciones y límites. Excluir numeración privada, atribuciones de elaboración y relatos de conversaciones. Conservar créditos, licencias y referencias técnicas legítimas. No publicar secretos, autenticaciones ni enlaces reutilizables de acceso. Los títulos propuestos siguen `tipo: descripción`, sin ámbito entre paréntesis.
