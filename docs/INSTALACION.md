# Validación e instalación

## Procedimiento vigente de entrega

La organización compartida ya está instalada; no necesita reinstalación para usar la aplicación. Este apartado reúne el procedimiento reproducible para un destino autorizado y los pasos de actualización. Los apartados posteriores conservan los resultados históricos por fase y sus errores; sus asignaciones temporales no son pasos vigentes. Estado de aceptación y límites en [ENTREGA-V1.md](ENTREGA-V1.md).

### Prerrequisitos y permisos

- Organización de desarrollo autorizada, API 65.0 y cuenta técnica contrastada por identidad, edición y registro privado; alias explícito en cada operación remota. No usar una organización de producción ni asumir exclusividad por el nombre del alias.
- CLI Salesforce instalada y autenticación técnica local. Para modificar metadatos se requieren los permisos de API y modificación de metadatos existentes; la configuración de perfil/identidades y asignaciones requiere los permisos administrativos correspondientes. No concederlos a miembros ni coordinación.
- Node >=22 y dependencias locales fijadas para Jest. Usar npm ci en una instalación local nueva; no actualizar herramientas globales como parte del despliegue.
- Perfil propio P07_AccesoMinimo asociado a Salesforce Platform e identidades ficticias autorizadas. En un destino nuevo, comprobar primero capacidad y crear ese perfil mínimo como se describe en Habilitación funcional de fase 3B; no clonar perfiles amplios. El paquete de metadatos no crea usuarios, asignaciones o pertenencias. En el destino actual existen tres identidades y no hay que recrearlas.
- Para desarrollo y comprobaciones ordinarias no se necesitan roles temporales, trazas ni Login As. El acceso legítimo a cada identidad se prepara por separado; las excepciones de ensayos anteriores están cerradas.

### Paquete y despliegue

Las fuentes actuales de force-app/main/default contienen conjuntamente modelo, defensas, servicios, pruebas Apex, cuadrícula, consulta, navegación, perfil, permisos y el informe estándar conservado. El despliegue completo resuelve conjuntamente las referencias entre esas piezas; no encadenar manifiestos históricos parciales sin revisar sus dependencias actuales. Los manifiestos de fase siguen siendo útiles para actualizaciones acotadas de componentes comprendidos.

En un destino nuevo o para revisar el empaquetado completo, convertir localmente a un directorio nuevo:

~~~powershell
sf project convert source --root-dir force-app/main/default --output-dir tmp/paquete-v1-NUEVO --api-version 65.0 --json
~~~

Esta conversión se comprobó en la entrega final. No compila Apex en Salesforce, no prueba permisos y no demuestra instalación limpia.

Antes de escribir, recuperar los componentes existentes a otra carpeta y comparar diferencias. Resolver colisiones o modificaciones remotas antes de continuar. Sustituir DESTINO_VERIFICADO por el alias cuya identidad se haya contrastado y ejecutar las pruebas locales pertinentes a los cambios:

~~~powershell
npm run test:unit
sf project deploy start --source-dir force-app/main/default --target-org DESTINO_VERIFICADO --api-version 65.0 --dry-run --test-level RunSpecifiedTests --tests P07_DedicacionServiceTest --tests P07_InformeServiceTest --wait 1 --json
~~~

Si el trabajo sigue activo, consultar su identificador con project deploy report y el mismo destino hasta el resultado final. Exigir Succeeded, success=true y checkOnly=true; no ignorar errores ni confundir una respuesta asíncrona con finalización. Solo tras validación satisfactoria, desplegar las mismas fuentes sin modificarlas:

~~~powershell
sf project deploy start --source-dir force-app/main/default --target-org DESTINO_VERIFICADO --api-version 65.0 --test-level RunSpecifiedTests --tests P07_DedicacionServiceTest --tests P07_InformeServiceTest --wait 1 --json
sf project deploy report --job-id ID_DESPLIEGUE --target-org DESTINO_VERIFICADO --api-version 65.0 --json
sf project retrieve start --source-dir force-app/main/default --target-org DESTINO_VERIFICADO --api-version 65.0 --output-dir tmp/contraste-v1-NUEVO --wait 1 --json
~~~

Esperar éxito final del despliegue y recuperación. Contrastar fuentes y documentar únicamente las normalizaciones de formato identificadas. Para una corrección parcial, sustituir source-dir por el manifiesto acotado apropiado y ejecutar las pruebas afectadas. **La entrega final no ejecutó estos despliegues ni una instalación limpia**: el destino ya estaba instalado y no hubo cambios de producto.

### Habilitación funcional vigente

1. En Setup, mantener Private interno/externo para ProyectoDedicacion__c y SemanaDedicacion__c, y ControlledByParent para DedicacionDiaria__c. Desactivar y comprobar visualmente la concesión de acceso por jerarquía en proyecto y semana; este ajuste no se representa con un atributo XML inventado. Los tres grupos P07 mantienen doesIncludeBosses=false.
2. Verificar perfil mínimo, aplicación P07 Dedicación, pestañas y layouts. No sustituir aplicaciones o páginas globales ajenas. Los miembros y coordinación no reciben Create/Edit/Delete directos en los objetos; el servicio aplica las escrituras autorizadas bajo sus defensas.
3. Asignar únicamente los conjuntos de la función:

| Función | Conjuntos explícitos |
|---|---|
| A y B | P07_MiembroLectura, P07_GuardadoPropio, P07_ConsultaInforme |
| Coordinación | P07_CoordinacionLectura, P07_ServicioLectura, P07_ConsultaInforme |

4. Configurar las pertenencias directas: A/B/coordinación en P07_Participantes; A en P07_MiembrosAmbito; coordinación en P07_CoordinacionAmbito. B queda fuera de titulares y receptor del ámbito. Son cinco pertenencias y nueve asignaciones explícitas en esta demostración. Mantener los roles ordinarios originales, nulos en estas tres identidades.
5. No asignar P07_InformesLectura ni habilitar RunReports. El Report estándar puede permanecer instalado, pero la función operativa es Consulta de dedicación. Verificar permisos efectivos, incluido el perfil y cualquier grupo de permisos, además de las asignaciones nominales.
6. Preparar solo el catálogo ficticio autorizado mediante permisos técnicos acotados; no conceder su administración a funciones ordinarias. Introducir dedicaciones mediante la aplicación, nunca con claves canónicas manuales. No modificar el catálogo o histórico existente para fabricar una demostración.
7. Verificar acceso propio/ajeno, consulta y totales en sesiones legítimas, conservación del destino compartido y estado final de auxiliares. Usar el [guion de demostración](ENTREGA-V1.md#demostración-breve). Una instalación o compilación satisfactoria no cierra los criterios concurrentes pendientes.

## Estado histórico del procedimiento

Fase 1B técnica completada el 24/11/2026 en la Developer Edition compartida con P06, utilizando API 65.0 y destino explícito p06-renovaciones-dev. Se partió de 50354b06ffd6c9d11fb8ec1afebb10b49df47214 y se corrigieron localmente dos literales de la regla de catálogo. [STATUS.md](STATUS.md) y la [evidencia de fase 1B](evidencias/FASE-1B.json) registran los trabajos terminados, los rechazos previos y las huellas exactas del paquete aceptado.

El paquete seleccionado por [fase-1a.xml](../manifest/fase-1a.xml) contiene tres objetos con doce campos y nueve validaciones, tres grupos, dos permisos de lectura y dos reglas de compartición. No contiene Apex, LWC, datos, asignaciones ni componentes destructivos. El despliegue y el ajuste de jerarquía ya están realizados; estos comandos documentan el procedimiento y no implican que deba repetirse.

## Destino y autenticación

El destino de esta instalación es compartido con P06. La autorización se limita al paquete P07 y a la jerarquía de proyecto y semana; se conservan los componentes, datos, usuarios y asignaciones anteriores. El alias operativo conserva su nombre p06-renovaciones-dev: no representa una organización independiente ni implica cambiar de repositorio.

Se comprobó que la autenticación técnica existente respondía y coincidía con la organización y la sesión de navegador previstas. No fue necesario iniciar otra autorización. Si falta autenticación en otro equipo, completar el acceso exclusivamente en el navegador y contrastar después la identidad con el registro privado del destino:

~~~powershell
sf org login web --alias p06-renovaciones-dev --instance-url https://login.salesforce.com --browser chrome
~~~

Este comando de autenticación no se ejecutó en la fase 1B completada. Se omiten --set-default y --set-default-dev-hub. No publicar credenciales, tokens, recibos de autenticación ni enlaces reutilizables. [Referencia oficial](https://developer.salesforce.com/docs/platform/salesforce-cli-reference/guide/cli_reference_org_login_web.html).

## Verificación previa del destino

Antes de validar o desplegar:

1. Contrastar el identificador de organización y la cuenta técnica con el registro privado del destino compartido. Un alias por sí solo no acredita identidad.
2. Comprobar OrganizationType=Developer Edition. IsSandbox=false no basta para identificar el tipo de entorno.
3. Confirmar respuesta de API 65.0 y permisos efectivos para API, metadatos y compartición. Utilizar los privilegios técnicos existentes; no ampliar permisos de funciones ordinarias.
4. Consultar licencias totales y usadas. La fase 1B observó cuatro licencias Salesforce ocupadas y seis Platform libres. Las tres identidades funcionales previstas requieren configuración y comprobación posteriores; no crearlas ni asignarlas durante esta instalación.
5. Inspeccionar los diez miembros del manifiesto. Antes del despliegue inicial no existían componentes P07. En operaciones posteriores, recuperar y comparar primero cualquier componente existente; no sobrescribir diferencias remotas no comprendidas.
6. Capturar referencia de fuentes, cambios pendientes y huellas SHA-256. Una corrección requiere nuevas huellas y otra validación. Conservar una referencia de los componentes, registros y asignaciones P06 que permita contrastar su conservación al terminar.

Los recibos completos e inventarios identificativos permanecen en .private/ o tmp/, ambos excluidos de Git. Las evidencias públicas contienen resultados sanitizados. No se modifica la configuración global de herramientas ni se consulta otro destino por defecto.

## Validación remota sin persistencia

Se utilizó project deploy start con --dry-run para validar sin persistir, NoTestRun y destino/API explícitos:

~~~powershell
sf project deploy start --manifest manifest/fase-1a.xml --target-org p06-renovaciones-dev --api-version 65.0 --test-level NoTestRun --dry-run --async --json
~~~

Este comando es una validación remota, no una conversión local. NoTestRun significa que no se ejecutan pruebas Apex; no acredita cobertura. La ausencia de clases en el paquete no permite inventar pruebas ejecutadas.

La respuesta inicial asíncrona no demuestra éxito. Consultar el trabajo identificado hasta que termine; sustituir ID_VALIDACION por el identificador devuelto y conservar el mismo destino:

~~~powershell
sf project deploy report --job-id ID_VALIDACION --target-org p06-renovaciones-dev --json
~~~

La ayuda instalada de project deploy report no admite --api-version; no se añade ese flag al seguimiento. La operación inicial sí fija API 65.0 y el informe se solicita para su identificador exacto, con destino explícito.

Exigir estado final Succeeded, success=true, checkOnly=true y ausencia de errores de componentes. No utilizar --ignore-errors, --ignore-warnings o --ignore-conflicts. Ante un rechazo, conservar el error, corregir únicamente el componente afectado y repetir las comprobaciones y la validación necesarias. [Referencia de despliegue y dry-run](https://developer.salesforce.com/docs/platform/salesforce-cli-reference/guide/cli_reference_project_deploy_start.html).

### Literales de criterios de casilla

La regla P07_CatalogoParticipantes compara Activo__c con Verdadero y Falso, usando 1 OR 2. En el destino y con la cuenta técnica verificados, Salesforce rechazó true/false y True/False y exigió esos literales localizados. Se corrigieron únicamente los dos valores y se repitió la validación completa; no se modificó el idioma del usuario ni la lógica de acceso. En otro contexto de idioma deberá comprobarse la aceptación mediante validación remota antes de desplegar.

## Despliegue inicial

Solo después de identidad confirmada, conflictos resueltos y validación satisfactoria. Volver a contrastar la identidad y las huellas del paquete validado. Si cambian las fuentes o el destino, repetir la validación.

~~~powershell
sf project deploy start --manifest manifest/fase-1a.xml --target-org p06-renovaciones-dev --api-version 65.0 --test-level NoTestRun --async --json
~~~

Esta operación sí persiste los metadatos. Registrar el recibo separado del de validación y consultar su identificador con project deploy report, especificando otra vez el destino explícito. Exigir estado final Succeeded, success=true, checkOnly=false y ausencia de errores; una respuesta inicial o un estado parcial no completan la instalación.

## Contraste de componentes instalados

Recuperar los componentes del manifiesto en un directorio temporal nuevo bajo tmp/, fuera de force-app. Comparar definiciones por significado, considerando valores predeterminados y normalización de Salesforce. No reemplazar las fuentes con la recuperación.

Verificar como mínimo:

- Tres objetos y doce campos, etiquetas, tipos, longitudes, precisión y obligatoriedad.
- Nueve validaciones activas con sus fórmulas y mensajes; ninguna retirada para facilitar el despliegue.
- Claves únicas, referencia User, lookup obligatorio al proyecto con Restrict y master-detail sin reparentado.
- Resumen semanal con suma de Minutos__c por Semana__c, sin excluir proyectos inactivos.
- OWD Private en proyecto y semana, ControlledByParent en detalle; acceso interno y externo coherentes.
- Dos Permission Sets sin escritura ordinaria ni privilegios amplios; FLS conforme a las fuentes.
- Tres grupos con doesIncludeBosses=false y cero miembros; dos reglas de compartición Read con los grupos y criterios previstos.
- Ausencia de asignaciones de los permisos P07 y de registros de proyecto, semana o dedicación creados por este procedimiento.

No crear semanas ni dedicaciones para ensayar el esquema con claves manuales. La inspección de definiciones aceptadas no demuestra agregación funcional, atomicidad, concurrencia, permisos efectivos ni comportamiento de la futura aplicación.

## Ajuste de jerarquía en Setup

El ajuste quedó aplicado y verificado en fase 1B. Para una instalación que aún lo requiera, comprobar primero la identidad del destino compartido y limitar los cambios a las dos filas P07:

1. Abrir Setup, buscar Sharing Settings y entrar en la configuración de compartición.
2. En Organization-Wide Defaults, pulsar Edit.
3. Localizar Proyecto de dedicación y Semana de dedicación. Mantener sus accesos internos y externos en Private.
4. Desmarcar Grant Access Using Hierarchies para ambos objetos. No modificar las filas de otros objetos. El detalle permanece Controlled by Parent.
5. Guardar y esperar a que termine cualquier recálculo. Volver a abrir la configuración y comprobar que ambas opciones continúan desmarcadas.

Comparar el formulario antes y después para descartar cambios en otras filas. La ejecución de fase 1B contrastó 375 controles y confirmó únicamente las dos casillas previstas, con lectura posterior tras reabrir la edición. Conservar evidencia sanitizada de esa lectura. Si no se dispone del acceso necesario a Setup, registrar el ajuste y su verificación como pendientes. doesIncludeBosses=false en los grupos no sustituye esta configuración. [Procedimiento oficial](https://help.salesforce.com/s/articleView?id=sf.admin_sharing.htm&language=en_US&type=5).

Los grupos permanecen vacíos y los permisos sin asignaciones. El ajuste de jerarquía tampoco sustituye las futuras pruebas con identidades funcionales.

## Continuidad

Al terminar, documentar por separado validación, despliegue, contraste, jerarquía y capacidad de identidades. Mantener pendientes los criterios funcionales hasta disponer de sus pruebas. El servicio y las protecciones se incorporaron posteriormente mediante el procedimiento de fase 2A siguiente.

## Actualización de fase 2A ejecutada

La base 816b8d13e83b08686e5ce747a17d17e5eff8fc51 ya tenía instalado el esquema. El manifiesto [fase-2a.xml](../manifest/fase-2a.xml) selecciona ocho miembros: servicio, clase de pruebas, dos triggers, dos permisos personalizados y dos Permission Sets de acceso a las operaciones. No reinstala el esquema, cambia jerarquía o asigna permisos.

Se verificó la identidad contra el registro privado y se comprobó que ninguno de los ocho nombres nuevos existía en el destino. Ante componentes existentes en una instalación posterior, recuperar y comprender sus diferencias antes de sobrescribirlos. Los grupos y permisos de lectura de fase 1B son prerrequisitos; las pruebas aisladas requieren un perfil Salesforce Platform mínimo, sin acceso previo a los objetos personalizados. No se amplían privilegios para hacer pasar las pruebas.

Validación ejecutada con pruebas específicas:

~~~powershell
sf project deploy start --manifest manifest/fase-2a.xml --target-org p06-renovaciones-dev --api-version 65.0 --test-level RunSpecifiedTests --tests P07_DedicacionServiceTest --dry-run --async --json
sf project deploy report --job-id ID_VALIDACION --target-org p06-renovaciones-dev --json
~~~

Exigir Succeeded, success=true, checkOnly=true, cero errores y resultados de pruebas y cobertura aceptados. Conservar recibos fallidos; cualquier corrección de fuentes exige repetir la validación. Después de contrastar otra vez identidad y huellas del paquete:

~~~powershell
sf project deploy start --manifest manifest/fase-2a.xml --target-org p06-renovaciones-dev --api-version 65.0 --test-level RunSpecifiedTests --tests P07_DedicacionServiceTest --async --json
sf project deploy report --job-id ID_DESPLIEGUE --target-org p06-renovaciones-dev --json
~~~

El resultado final debe tener checkOnly=false y pruebas satisfactorias. No se utiliza NoTestRun ni se ejecuta la batería P06. La respuesta inicial Queued no completa ninguna operación. La validación final 0Afg700000L9ei5CAB y el despliegue 0Afg700000L9H7ECAV finalizaron correctamente con 18 pruebas; el servicio cubre 276/282 líneas y ambos triggers 1/1.

La recuperación se realizó en una carpeta temporal separada:

~~~powershell
sf project retrieve start --manifest manifest/fase-2a.xml --target-org p06-renovaciones-dev --api-version 65.0 --output-dir tmp/fase-2a-retrieve-20261124 --wait 1 --json
~~~

En una ejecución posterior utilizar otra carpeta nueva. Comparar código y XML sin reemplazar las fuentes. Se contrastaron doce archivos: Salesforce omite el salto de línea final del código y explicita isLicensed=false en CustomPermission. No aparecieron diferencias funcionales. Las trece huellas del manifiesto y fuentes coinciden con la validación final.

El contraste posterior confirmó cero registros P07, grupos sin miembros, cuatro Permission Sets sin asignaciones y licencias sin cambios. Los usuarios y datos de SeeAllData=false no persistieron. El inventario acotado P06 no presenta diferencias. Detalles, fallos y límites en [STATUS.md](STATUS.md) y [FASE-2A.json](evidencias/FASE-2A.json).

Esta actualización acredita servicio y pruebas aisladas, no habilitación de funciones ordinarias. La asignación de usuarios, catálogo funcional, sesiones, LWC e informe corresponde a fases posteriores; no cargar dedicaciones mediante claves manuales.

## Cliente LWC de fase 3A

El esquema, servicio y permisos de las fases anteriores son prerrequisitos ya instalados. El manifiesto [fase-3a.xml](../manifest/fase-3a.xml) incluye únicamente LightningComponentBundle:p07DedicacionSemanal. No contiene Apex, perfiles, permisos, asignaciones, datos, páginas ni activaciones.

### Dependencias y comprobación local

Node 24.13.0 y npm 11.6.2 fueron las versiones ejecutadas. El proyecto declara Node >=22. La dependencia directa de desarrollo @salesforce/sfdx-lwc-jest se fija a 7.1.2, etiqueta winter26 consultada para la base API 65.0. Incluye Jest 29.7.0 y compilador LWC 8.20.4; Jest admite Node >=18. El lockfile fija el árbol transitivo. No hay dependencias de interfaz ni herramientas globales nuevas.

~~~powershell
npm ci
npm run test:unit
npm run test:unit:coverage
~~~

Se ejecutó npm ci con --no-audit --no-fund y después la batería con cobertura. Los archivos de pruebas se seleccionan mediante **/__tests__/**/*.test.js; fixtures.js aporta datos ficticios y no se ejecuta como suite. node_modules y coverage están excluidos de Git; __tests__ queda excluido del despliegue por .forceignore.

La instalación emitió avisos de obsolescencia de dependencias transitivas, conservados en el recibo local. La compatibilidad descrita corresponde a instalación y pruebas satisfactorias en las versiones indicadas, no a una auditoría completa de dependencias. [Instalación oficial](https://developer.salesforce.com/docs/platform/lwc/guide/unit-testing-using-jest-installation.html) y [versionado del ejecutor](https://github.com/salesforce/sfdx-lwc-jest).

### Validación y despliegue acotados

Verificar identidad y ausencia de colisión del bundle antes de escribir. Si existe en otra instalación, recuperar y revisar sus diferencias. En esta fase se usó el siguiente procedimiento, conservando huellas del bundle y manifiesto:

~~~powershell
sf project deploy start --manifest manifest/fase-3a.xml --target-org p06-renovaciones-dev --api-version 65.0 --test-level RunSpecifiedTests --tests P07_DedicacionServiceTest --dry-run --async --json
sf project deploy report --job-id ID_VALIDACION --target-org p06-renovaciones-dev --json
sf project deploy start --manifest manifest/fase-3a.xml --target-org p06-renovaciones-dev --api-version 65.0 --test-level RunSpecifiedTests --tests P07_DedicacionServiceTest --async --json
sf project deploy report --job-id ID_DESPLIEGUE --target-org p06-renovaciones-dev --json
~~~

Desplegar solo tras validación final satisfactoria y comprobación de identidad y fuentes iguales. Las pruebas Apex seleccionadas son las dieciocho existentes de P07; no se ejecuta la batería P06. La respuesta asíncrona inicial no acredita finalización. Recuperar después el manifiesto en una carpeta temporal nueva, fuera de force-app, y contrastar los cinco archivos del bundle. Resultados concretos en [STATUS.md](STATUS.md).

### Incorporación a una página P07

El componente se expone como «P07 Dedicación semanal» para páginas de aplicación Lightning. [Configuración de targets](https://developer.salesforce.com/docs/platform/lwc/guide/reference-configuration-tags.html). Para la posterior demostración funcional:

1. En Lightning App Builder, crear o editar exclusivamente una página de aplicación P07.
2. Incorporar P07 Dedicación semanal y guardar esa página.
3. Configurar su acceso específico para la aplicación y funciones P07 autorizadas en la fase de demostración. No sustituir páginas P06 ni establecerla como predeterminada de toda la organización.

Esta fase no crea ni activa una página, no añade usuarios, no asigna permisos al administrador ni carga datos. Las funciones necesitan lectura efectiva, permiso de operación y acceso al catálogo según [ACCESO.md](ACCESO.md). La demostración real, sesiones, teclado y accesibilidad quedan pendientes; Jest utiliza stubs de Apex, controles base, zona horaria y diálogo.

## Habilitación funcional de fase 3B

El modelo, backend y LWC son prerrequisitos ya instalados. [fase-3b.xml](../manifest/fase-3b.xml) selecciona trece componentes: aplicación, página, cuatro pestañas, tres layouts, tres vistas y perfil propio. No incluye usuarios, asignaciones, pertenencias, catálogo ni dedicaciones.

Comprobar identidad, licencias Platform, componentes existentes y colisiones. Si P07_AccesoMinimo no existe, crear un Profile vacío mediante la API de registros con Name=P07_AccesoMinimo y el UserLicenseId de Salesforce Platform consultado en ese destino; verificar cero permisos de objetos y ausencia de permisos amplios antes de desplegar su configuración. Si existe, inspeccionarlo antes de reutilizarlo. No clonar un perfil estándar amplio. [Referencia Profile](https://developer.salesforce.com/docs/platform/object-reference/references/standard-objects/object-profile.html).

~~~powershell
sf project deploy start --manifest manifest/fase-3b.xml --target-org p06-renovaciones-dev --api-version 65.0 --test-level NoTestRun --dry-run --async --json
sf project deploy report --job-id ID_VALIDACION --target-org p06-renovaciones-dev --json
sf project deploy start --manifest manifest/fase-3b.xml --target-org p06-renovaciones-dev --api-version 65.0 --test-level NoTestRun --async --json
sf project deploy report --job-id ID_DESPLIEGUE --target-org p06-renovaciones-dev --json
sf project retrieve start --manifest manifest/fase-3b.xml --target-org p06-renovaciones-dev --api-version 65.0 --output-dir tmp/contraste-fase-3b-NUEVO --wait 1 --json
~~~

NoTestRun corresponde aquí a metadatos sin cambios de código. Una corrección de Apex o LWC exige las pruebas pertinentes. Exigir resultados finales satisfactorios y huellas iguales antes de desplegar. Recuperar en carpeta separada y documentar las normalizaciones de Salesforce en layouts y perfiles.

El perfil debe mostrar únicamente la aplicación P07, sus cuatro pestañas y los layouts previstos. La lectura se sostiene en CRUD/FLS y compartición, no en Readonly del layout: Salesforce normaliza campos obligatorios a Required. Las vistas P07_Accesibles se comparten con P07_Participantes y muestran solo registros ya accesibles para la sesión. No establecen una página global. [ListView](https://developer.salesforce.com/docs/platform/api-metadata/references/meta-types/metadata-listview.html).

Preparar o reutilizar únicamente identidades ficticias P07 verificadas, con perfil propio, sin rol ni concesiones amplias, locale es_ES, idioma español y zona Europe/Madrid. La creación mediante API debe desactivar notificaciones y UserPermissionsSFContentUser; no generar contraseñas ni enviar invitaciones. Comprobar capacidad y resultado completo. Usar nombres de usuario únicos y direcciones ficticias en un dominio reservado no utilizable.

Aplicar [ACCESO.md](ACCESO.md): dos permisos explícitos por identidad, tres participantes, A como único titular del ámbito y coordinación como único receptor. Comprobar permisos efectivos y sesiones reales. Login As necesita acceso legítimo y política compatible; la política usada temporalmente terminó desactivada. No reactivarla automáticamente al repetir estos comandos. [Políticas de acceso](https://help.salesforce.com/s/articleView?id=sf.admin_loginrestrict.htm&language=en_US&type=5).

Crear un catálogo ficticio pequeño con códigos únicos. Su administración necesita acceso al objeto y FLS de Activo__c; cualquier concesión temporal debe ser acotada, retirada y contrastada. Introducir dedicaciones exclusivamente desde el flujo de la aplicación. Desactivar el proyecto histórico después de confirmar sus líneas; nunca fabricar cabeceras, claves o revisiones.

Entrar en P07 Dedicación y utilizar Mi dedicación o seleccionar P07 Semanas accesibles, P07 Dedicaciones accesibles y P07 Proyectos accesibles en las pestañas estándar. Coordinación consulta el ámbito en estas vistas; la cuadrícula sigue siendo propia. Probar también URLs conocidas, edición denegada y retirada/restauración de A, esperando el recálculo.

Los datos de esta ejecución se conservan. No repetir altas, borrados o cambios de grupo como limpieza automática. Los límites y la revisión manual de [ACEPTACION.md](ACEPTACION.md) no sustituyen los resultados obtenidos en [STATUS.md](STATUS.md).

## Instalación incremental de fase 4

Estado final de esta ejecución: informe instalado y permiso de ejecución retirado de las tres identidades. Los pasos de asignación se conservan como antecedente; no deben repetirse sin resolver el aislamiento frente a informes públicos ajenos.

El 25/11/2026 se instaló [fase-4.xml](../manifest/fase-4.xml) sobre la habilitación de fase 3B. Requiere los objetos con informes habilitados, sus relaciones, los grupos y las tres identidades P07 existentes. No reinstala el esquema, perfil, página, Apex ni LWC.

El manifiesto contiene P07_Dedicacion como aplicación y carpeta, el informe P07_Dedicacion/DedicacionSemanal y P07_InformesLectura. El tipo estándar de semanas con dedicaciones y proyecto se verificó mediante Analytics API 65.0; no hay ReportType personalizado. La carpeta se incluye como miembro de Report en el manifiesto.

Tras contrastar identidad, diferencias remotas, cambios locales y huellas, validar:

~~~powershell
sf project deploy start --manifest manifest/fase-4.xml --target-org p06-renovaciones-dev --api-version 65.0 --test-level NoTestRun --dry-run --wait 1 --json
~~~

Esperar el resultado final con el identificador devuelto si el trabajo sigue activo. Solo con Succeeded, success=true y checkOnly=true, desplegar las mismas fuentes:

~~~powershell
sf project deploy start --manifest manifest/fase-4.xml --target-org p06-renovaciones-dev --api-version 65.0 --test-level NoTestRun --wait 1 --json
~~~

Exigir Succeeded, success=true y checkOnly=false. Recuperar en un directorio separado y contrastar las cuatro definiciones sin sobrescribir las fuentes. La recuperación ejecutada terminó con 09Sg700000bh8jOEAQ; las normalizaciones admitidas están en [STATUS.md](STATUS.md).

La validación exigió dos correcciones concretas: Metadata API utiliza FK_$ProyectoDedicacion__c.Codigo__c para esa columna relacionada, y los campos agrupados no se repiten en columns. Se conservaron ambos rechazos antes de la validación satisfactoria.

La asignación del nuevo permiso no forma parte del despliegue de metadatos. Tras comprobar su contenido, se asignó P07_InformesLectura exclusivamente a las tres identidades existentes: habilita RunReports y la pestaña Informes. Verificar View para P07_Participantes en la carpeta, ausencia de permisos amplios o escritura, conservación de grupos y nueve asignaciones explícitas totales. No asignar por nombre ambiguo ni crear usuarios adicionales.

La comprobación técnica y las sesiones reales de A, B y coordinación verificaron sumas y ámbito. El acceso adicional a un informe público estándar motivó la retirada de las tres asignaciones: seis explícitas finales y RunReports=false. La asignación descrita arriba es un antecedente, no un paso que deba repetirse sin resolver el aislamiento. Informe instalado sin habilitación funcional; véase [INFORME.md](INFORME.md).

## Corrección incremental del teclado de fase 4

[revision-fase-4.xml](../manifest/revision-fase-4.xml) contiene únicamente p07DedicacionSemanal. Ejecutar las pruebas locales y validar con destino verificado:

~~~powershell
npm run test:unit
sf project deploy start --manifest manifest/revision-fase-4.xml --target-org p06-renovaciones-dev --api-version 65.0 --test-level NoTestRun --dry-run --wait 1 --json
sf project deploy report --job-id ID_VALIDACION --target-org p06-renovaciones-dev --json
~~~

Solo tras resultado final Succeeded y checkOnly=true, desplegar las mismas fuentes:

~~~powershell
sf project deploy start --manifest manifest/revision-fase-4.xml --target-org p06-renovaciones-dev --api-version 65.0 --test-level NoTestRun --wait 1 --json
sf project deploy report --job-id ID_DESPLIEGUE --target-org p06-renovaciones-dev --json
sf project retrieve start --manifest manifest/revision-fase-4.xml --target-org p06-renovaciones-dev --api-version 65.0 --output-dir tmp/contraste-revision-fase-4-NUEVO --wait 1 --json
~~~

NoTestRun no ejecuta Jest: las 49 pruebas locales y la compilación remota son evidencias distintas. Contrastar cinco archivos recuperados y huellas del paquete. Recargar completamente la página antes de probar el módulo actualizado. El recorrido de teclado no necesita guardar dedicaciones: descartar el borrador y comprobar datos y revisión conservados. Las sesiones requieren acceso legítimo; estos comandos no habilitan políticas globales.

## Consulta operativa de fase 4B

Prerrequisitos: fases anteriores instaladas, perfil e identidades P07 existentes y permisos de lectura/operación conservados. Verificar identidad del destino compartido, conflictos de nombres, estado local e inventario antes de operar. No reinstalar fases anteriores ni asignar P07_InformesLectura.

El manifiesto fase-4b.xml contiene dos clases, un bundle LWC, permiso, página, pestaña y la aplicación modificada. Validación ejecutada:

~~~powershell
sf project deploy start --manifest manifest/fase-4b.xml --target-org p06-renovaciones-dev --api-version 65.0 --dry-run --test-level RunSpecifiedTests --tests P07_InformeServiceTest --tests P07_DedicacionServiceTest --wait 1 --json
~~~

Tras el resultado final Succeeded, se ejecutó el mismo comando sin --dry-run sobre las mismas fuentes. Si una operación devuelve trabajo pendiente, consultar su identificador con project deploy report y destino explícito hasta el resultado final. La recuperación a una carpeta separada usa project retrieve start con el mismo manifiesto, destino y API; no sobrescribir las fuentes para contrastarlas.

Después del despliegue se verificó P07_ConsultaInforme y se crearon exactamente tres asignaciones para los identificadores ya comprobados de A, B y coordinación. No contiene CRUD/FLS, RunReports ni privilegios generales; sus concesiones son clase y pestaña. Conservar las seis asignaciones anteriores, grupos, perfiles y datos. Un despliegue de metadatos no crea esas asignaciones.

Los identificadores finales, contraste de fuentes y conservación están en [FASE-4B.md](FASE-4B.md). La instalación actual ya está completada; no repetirla para obtener una sesión funcional. La comprobación posterior necesita sesiones legítimas de las tres identidades, sin activar Login As o alterar políticas.
