# Registro de dedicación en Salesforce

Aplicación de demostración para registrar dedicación propia por proyecto y día, en semanas de lunes a domingo. Utiliza exclusivamente datos ficticios.

## Estado

V1 aceptada como demostración el **30/11/2026**, con 25 criterios y dos excepciones: **AC-07 inconcluso y AC-23 sin ensayo concurrente**. AC-22 acredita recuperación tras pérdida de respuesta; AC-24, aislamiento de un superior jerárquico fuera del ámbito. No se declara aptitud productiva. [Aceptación](docs/ACEPTACION.md), [entrega](docs/ENTREGA-V1.md) y [estado](docs/STATUS.md).

## Uso

1. Abrir **Registro de dedicación → Mi dedicación** y seleccionar una semana. El componente se llama **Dedicación semanal**.
2. Incorporar un proyecto activo e introducir horas en incrementos de 0,25. El borrador y sus totales son provisionales. Cero o vacío eliminan una dedicación editable al guardar.
3. Guardar el conjunto y comprobar el total confirmado. Ante conflicto o respuesta desconocida, consultar el estado actual y decidir qué conservar antes de otro guardado.
4. Abrir **Consulta de dedicación**. El miembro consulta lo propio y coordinación solo su ámbito. La consulta no edita registros y admite hasta 1.000 líneas completas; el exceso exige acotar.

No se admite dedicación futura ni editar histórico inactivo. Cerrar o recargar el navegador puede perder el borrador.

El paquete local comprobado el 08/12/2026 denomina **Registro de dedicación** a la aplicación y a la carpeta del informe **Dedicación semanal en minutos**. En el estado acreditado en Salesforce el 30/11/2026, el informe y su carpeta estaban instalados, el permiso de ejecución seguía sin asignar y `RunReports=false`; esa evidencia no acredita las etiquetas nuevas en la org. La consulta operativa utiliza LWC y Apex.

## Comprobación local

Node >=22, desde la raíz del repositorio:

~~~sh
npm ci
npm run test:unit
~~~

La referencia reproducible contiene cuatro suites y 92 pruebas. En Linux, colocar el repositorio fuera de `/tmp`, excluido por Jest. La cobertura opcional se obtiene con `npm run test:unit:coverage`. [Instalación](docs/INSTALACION.md) y [entorno](docs/ENVIRONMENT.md).

## Estructura

| Ruta | Contenido |
|---|---|
| `force-app/main/default` | Modelo, acceso, Apex, triggers, dos LWC y pruebas |
| `manifest/modelo-acceso.xml` | Modelo y acceso |
| `manifest/servicio-guardado.xml` | Guardado, defensas y pruebas Apex |
| `manifest/dedicacion-semanal.xml` | Componente semanal |
| `manifest/navegacion.xml` | Aplicación, páginas, pestañas, vistas, layouts y perfil |
| `manifest/informe-estandar.xml` | Informe estándar conservado, sin asignar su permiso |
| `manifest/consulta-dedicacion.xml` | Consulta operativa |
| `manifest/actualizacion-cuadricula.xml` | Actualización acotada de la cuadrícula |
| `manifest/contador-consulta.xml` | Presentación del contador de consulta |
| `docs/PROJECT_BRIEF.md` | Reglas y límites |
| `docs/MODELO_DATOS.md` | Objetos, campos y validaciones |
| `docs/ARQUITECTURA.md` | Contratos y transacciones |
| `docs/ACCESO.md` | Permisos y ámbito |
| `docs/ENTREGA-V1.md` | Demostración y continuidad |
| `docs/evidencias` | Trece JSON históricos inmutables |

Los nombres API instalados se conservan para mantener los enlaces entre componentes. El [inventario histórico](docs/STATUS.md#evidencias-históricas) permite reproducir las fuentes originales.

La Developer Edition compartida con renovaciones, sus datos y sus permisos quedan fuera de la actualización local. No incluye producción, datos reales, nóminas, facturación, validez laboral, aprobaciones, fichajes, integraciones ni procesos programados.
