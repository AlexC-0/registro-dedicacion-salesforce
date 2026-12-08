# Acceso y ámbito

## Modelo de seguridad

Proyecto y semana: `Private` interno/externo, con acceso por jerarquía desactivado y verificado históricamente en Setup. Detalle: `ControlledByParent`, sin reparentado. Los tres grupos tienen `doesIncludeBosses=false`. Ningún atributo XML inventado sustituye la configuración de jerarquía.

La regla `P07_CatalogoParticipantes` comparte en lectura proyectos activos e inactivos con participantes; usa `Activo__c` verdadero O falso, con literales localizados `Verdadero`/`Falso`. La regla de semanas comparte registros propiedad de miembros del ámbito con coordinación del ámbito. El detalle hereda acceso.

## Identidades ficticias y permisos efectivos

Último estado verificado el 30/11/2026; no se ha consultado de nuevo remotamente:

| Función | Conjuntos asignados | Grupos |
|---|---|---|
| Miembro A | `P07_MiembroLectura`, `P07_GuardadoPropio`, `P07_ConsultaInforme` | `P07_Participantes`, `P07_MiembrosAmbito` |
| Miembro B | `P07_MiembroLectura`, `P07_GuardadoPropio`, `P07_ConsultaInforme` | `P07_Participantes` |
| Coordinación | `P07_CoordinacionLectura`, `P07_ServicioLectura`, `P07_ConsultaInforme` | `P07_Participantes`, `P07_CoordinacionAmbito` |

Perfil propio `P07_AccesoMinimo`, Salesforce Platform, sin rol ni privilegios amplios. Nueve asignaciones y cinco pertenencias directas. Sin escritura directa, API, ViewAllData, ModifyAllData o View All/Modify All de objetos. `RunReports=false` efectivo, incluido el perfil; cero asignaciones de `P07_InformesLectura`.

Los permisos de lectura conceden Read y FLS necesarios. `P07_ServicioLectura` da acceso a `P07_DedicacionService` y `P07_Consultar`. `P07_GuardadoPropio` añade `P07_GuardarPropia`; el servidor escribe solo el estado autorizado propio. `P07_ConsultaInforme` concede únicamente clase `P07_InformeService` y pestaña `P07_InformeOperativo`, sin añadir CRUD/FLS ni permiso de operación.

## Superficies

En el paquete actual, **Registro de dedicación** es la aplicación del perfil. **Mi dedicación** abre la cuadrícula propia; **Consulta de dedicación**, la lectura operativa. Las vistas **Proyectos accesibles**, **Semanas accesibles** y **Dedicaciones accesibles** se comparten con participantes; `filterScope=Everything` no amplía acceso a registros.

El miembro registra y consulta únicamente lo propio aunque reciba otra semana compartida. Coordinación puede leer semanas de A, no B, y no editar dedicación ajena. Apex combina `with sharing`, permisos de operación, comprobaciones de esquema y `USER_MODE`. Una llamada directa en `runAs` no prueba la autorización de clase Lightning.

El paquete local comprobado el 08/12/2026 denomina **Registro de dedicación** a la aplicación y a la carpeta del informe estándar **Dedicación semanal en minutos**. En el estado acreditado en Salesforce el 30/11/2026, el informe y su carpeta estaban instalados; la carpeta conservaba View para participantes, `P07_InformesLectura` seguía sin asignar y `RunReports=false`. Esa evidencia no acredita las etiquetas nuevas en la org. La concesión general de informes se retiró al permitir abrir un informe público ajeno. La operación utiliza LWC/Apex sin `RunReports`.

## Evidencia y conservación

Sesiones reales: A=105 minutos, B=60, coordinación=105 de A, sin B. Nueve intentos de tres informes estándar conocidos terminaron sin ejecución/datos con error de `Report`. Retirada y restauración del ámbito, denegación de escritura y URLs ajenas tienen evidencia histórica. AC-24 añadió B como superior temporal fuera del ámbito: cabecera/detalle de A denegados, controles propios visibles, A conservó acceso, `UserRecordAccess` y comparticiones concordantes.

Roles originales restaurados y roles temporales retirados; `Login As=false`, `SecuritySettings` original, interceptores y sesiones delegadas retirados, sesión técnica verificada. No se reutilizan esas excepciones. [Consulta funcional](CONSULTA-VALIDACION.md), [jerarquía](ENTREGA-V1.md#ac-24-superior-jerárquico-fuera-del-ámbito) y [JSON históricos](STATUS.md#evidencias-históricas).
