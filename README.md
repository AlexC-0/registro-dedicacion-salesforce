# P07 — Registro semanal de dedicación a proyectos en Salesforce

Aplicación de demostración para registrar dedicación propia por proyecto y día en una cuadrícula semanal de lunes a domingo. Utiliza exclusivamente proyectos y registros ficticios.

## Estado

**V1 aceptada y cerrada como proyecto de demostración, con excepciones de validación en AC-07 y AC-23.** Modelo, guardado, cuadrícula y consulta están instalados. AC-22 demuestra recuperación tras pérdida de respuesta y AC-24 demuestra aislamiento de un superior jerárquico fuera del ámbito. AC-07 sigue inconcluso y AC-23 sin ensayo concurrente por falta de evidencia temporal suficiente; la aceptación no convierte esas limitaciones en pruebas superadas ni acredita aptitud productiva.

La validación previa conservó datos, permisos y P06; roles, trazas y Login As restaurados. El cierre es documental. La [continuidad futura](docs/ENTREGA-V1.md#continuidad-futura) queda prevista sin fecha ni autorización de inicio. Véanse la [entrega y demostración](docs/ENTREGA-V1.md), la [matriz de 25 criterios](docs/ACEPTACION.md), el [estado](docs/STATUS.md) y la [evidencia final](docs/evidencias/VALIDACION-FINAL.json).

## Alcance V1

- Cuadrícula LWC con borrador local y guardado conjunto mediante Apex.
- Horas decimales en incrementos exactos de 0,25; persistencia en minutos enteros.
- Validación en servidor, unicidad y protección frente a pantallas desactualizadas.
- Consulta de coordinación limitada a su ámbito e informe operativo.
- Permisos proporcionados y comprobaciones automatizadas y funcionales.

No incluye nóminas, facturación, control horario con validez laboral, aprobaciones, cierres, capacidad prevista, cronómetros, fichajes, integraciones, procesos programados, funcionamiento sin conexión, producción ni datos reales.

## Uso

1. Abrir P07 Dedicación con una identidad autorizada y elegir una semana en Mi dedicación.
2. Incorporar un proyecto activo y editar horas en incrementos de 0,25. Los importes pendientes son provisionales hasta guardar; 0 o vacío retiran una dedicación al confirmar.
3. Guardar el conjunto y comprobar el total confirmado. Ante conflicto o respuesta desconocida, consultar el estado actual y decidir qué conservar; no reenviar a ciegas.
4. Abrir Consulta de dedicación para una semana o intervalo. El miembro consulta lo propio y coordinación únicamente su ámbito; la consulta no edita datos.

El borrador no es persistente al cerrar el navegador. No se admite dedicación futura ni editar histórico de un proyecto inactivo. La consulta exige acotar si se superan 1.000 líneas. El informe estándar sigue instalado sin habilitación; la operación utiliza la consulta propia. [Instalación y permisos](docs/INSTALACION.md); [guion, portfolio y entrevista](docs/ENTREGA-V1.md#demostración-breve).

## Estructura

| Ruta | Contenido |
|---|---|
| `force-app/main/default` | Modelo, acceso, Apex, triggers, cuadrícula LWC y pruebas |
| `manifest/fase-1a.xml` | Selección explícita del modelo y acceso de fase 1A |
| `manifest/fase-2a.xml` | Servicio, triggers, permisos de operación y pruebas de fase 2A |
| `manifest/fase-3a.xml` | Bundle LWC, sin reinstalar el backend |
| `manifest/fase-3b.xml` | Aplicación, página, pestañas, layouts, vistas y perfil P07 |
| `manifest/fase-4.xml` | Informe, carpeta, permiso de ejecución y navegación |
| `manifest/fase-4b.xml` | Consulta Apex/LWC, pruebas, permiso, página, pestaña y navegación |
| `manifest/revision-fase-4.xml` | Corrección acotada de la cuadrícula LWC |
| `manifest/revision-f4c-01.xml` | Corrección singular/plural de la consulta LWC |
| `package.json`, `package-lock.json`, `jest.config.js` | Dependencias locales fijadas y pruebas Jest |
| `sfdx-project.json` | Proyecto DX; API 65.0 |
| `docs/PROJECT_BRIEF.md` | Objetivos, reglas y límites |
| `docs/MODELO_DATOS.md` | Modelo exacto y separación de restricciones declarativas y de servidor |
| `docs/ARQUITECTURA.md` | Guardado, concurrencia y decisiones de implementación |
| `docs/ACCESO.md` | Matriz de acceso e identidades de prueba |
| `docs/ACEPTACION.md` | Criterios, evidencias y excepciones aceptadas |
| `docs/ENVIRONMENT.md` | Herramientas y destino compartido verificado |
| `docs/STATUS.md` | Estado vigente y antecedentes |
| `docs/ENTREGA-V1.md` | Aceptación, demostración, material de presentación y continuidad |
| `docs/INSTALACION.md` | Destino, validación remota, instalación y jerarquía |

## Preparación

El repositorio es independiente y el destino de desarrollo se comparte con P06. Las operaciones usan un alias explícito cuya identidad se verifica con un registro privado. El repositorio no contiene credenciales, usuarios reales ni datos importados de otras organizaciones.

Para las pruebas locales: npm ci y npm run test:unit; npm run test:unit:coverage genera cobertura. Dependencia de desarrollo fijada: @salesforce/sfdx-lwc-jest 7.1.2, comprobada con Node 24.13.0. No hay dependencias de interfaz. [INSTALACION.md](docs/INSTALACION.md) detalla prerrequisitos, despliegue e incorporación del componente a una página P07; la fase 3B habilitó la página y las identidades descritas en [ACCESO.md](docs/ACCESO.md).
