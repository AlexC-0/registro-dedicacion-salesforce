# Validación e instalación

## Alcance

La org compartida ya está instalada y queda fuera del mantenimiento local. Este procedimiento documenta una futura instalación en un destino de desarrollo expresamente autorizado; no autoriza a ejecutarla. La instalación limpia no se ha ensayado. [Estado y evidencias](STATUS.md).

## Comprobación local

Requiere Node >=22 y npm. Desde la raíz, fuera de `/tmp` en Linux:

~~~sh
npm ci
npm run test:unit
git diff --check
~~~

Salesforce CLI permite ensamblar metadatos sin conexión:

~~~sh
sf project convert source --root-dir force-app/main/default --output-dir tmp/metadatos-convertidos --api-version 65.0 --json
~~~

Usar una carpeta temporal nueva, no oculta y fuera de las fuentes. La conversión verifica formato e inventario; no compila Apex ni acredita seguridad o instalación remota.

## Destino y validación remota futura

Contrastar identidad de organización, cuenta técnica y API 65.0 con el registro privado. Un alias por sí solo no acredita identidad. Verificar edición, capacidad Platform, perfil mínimo, fuentes existentes y conservación de componentes ajenos. Nunca reutilizar la org compartida por continuidad de una autorización histórica.

Con alcance remoto específico y `DESTINO_VERIFICADO` sustituido por el destino contrastado:

~~~sh
sf project deploy start --source-dir force-app/main/default --target-org DESTINO_VERIFICADO --api-version 65.0 --dry-run --test-level RunSpecifiedTests --tests P07_DedicacionServiceTest --tests P07_InformeServiceTest --wait 1 --json
sf project deploy start --source-dir force-app/main/default --target-org DESTINO_VERIFICADO --api-version 65.0 --test-level RunSpecifiedTests --tests P07_DedicacionServiceTest --tests P07_InformeServiceTest --wait 1 --json
~~~

Desplegar únicamente fuentes iguales a las validadas y tras resultado final satisfactorio; una respuesta pendiente no completa la operación. Consultar su identificador exacto con `sf project deploy report --job-id TRABAJO --target-org DESTINO_VERIFICADO --json`. Recuperar después las fuentes y contrastarlas. Conservar fallos relevantes y resultados Apex por separado de Jest.

## Acceso y navegación

1. Mantener `Private` para proyecto/semana y `ControlledByParent` para detalle. Desactivar y comprobar visualmente acceso por jerarquía en proyecto y semana; no inventar un atributo XML para ese ajuste. Los grupos conservan `doesIncludeBosses=false`.
2. Preparar el perfil mínimo `P07_AccesoMinimo` sobre Salesforce Platform sin clonar privilegios amplios. El paquete no crea usuarios, asignaciones ni pertenencias. En un destino nuevo, comprobar previamente la creación del perfil y la aceptación del despliegue. Usar identidades ficticias únicas en `@example.invalid`, sin correos, invitaciones o contraseñas nuevas.
3. Verificar **Registro de dedicación**, las pestañas **Mi dedicación** y **Consulta de dedicación**, y los componentes **Dedicación semanal** y **Consulta de dedicación**. Limitar cualquier activación a la aplicación; no sustituir páginas globales o ajenas.
4. Asignar a cada miembro `P07_MiembroLectura`, `P07_GuardadoPropio` y `P07_ConsultaInforme`; a coordinación, `P07_CoordinacionLectura`, `P07_ServicioLectura` y `P07_ConsultaInforme`. Ninguno recibe escritura directa en objetos.
5. Participantes: A/B/coordinación en `P07_Participantes`; A en `P07_MiembrosAmbito`; coordinación en `P07_CoordinacionAmbito`. B queda fuera del ámbito. Son cinco pertenencias y nueve asignaciones en la demostración conservada.
6. No asignar `P07_InformesLectura` ni habilitar `RunReports`. Verificar permisos efectivos, incluido el perfil y grupos de permisos. El informe **Dedicación semanal en minutos** queda en la carpeta **Registro de dedicación**, sin habilitación.

Las vistas **Proyectos accesibles**, **Semanas accesibles** y **Dedicaciones accesibles** muestran solo registros legibles para la sesión. En Lightning App Builder, seleccionar **Dedicación semanal** para la página de registro. Miembro registra lo propio; coordinación consulta el ámbito mediante **Consulta de dedicación**, no mediante su cuadrícula propia.

Los [manifiestos por operación](../README.md#estructura) conservan sus miembros instalados. `informe-estandar.xml` incluye un permiso con capacidad general de informes que permanece sin asignar. Los criterios de casilla de la regla de catálogo utilizan los literales localizados `Verdadero`/`Falso`; los rechazos históricos de otras variantes están conservados y otra localización exige validación remota.

Referencias: [tipos de componente LWC](https://developer.salesforce.com/docs/platform/lwc/guide/reference-configuration-tags.html), [Profile](https://developer.salesforce.com/docs/platform/object-reference/references/standard-objects/object-profile.html) y [ListView](https://developer.salesforce.com/docs/platform/api-metadata/references/meta-types/metadata-listview.html).
