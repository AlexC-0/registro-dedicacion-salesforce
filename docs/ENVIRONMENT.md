# Entorno

## Reproducción local

Node >=22 y npm, con dependencias fijadas por `package-lock.json`. `@salesforce/sfdx-lwc-jest` 7.1.2 es una dependencia de desarrollo; no añade dependencias de interfaz. La referencia histórica utilizó Node 24.13.0 y npm 11.6.2, Jest 29.7.0 y compilador LWC 8.20.4.

Ejecutar `npm ci` y `npm run test:unit` desde la raíz. Jest excluye `/tmp/` y `/.private/`; en Linux usar otra ruta para el checkout. Los mocks representan Apex como promesas de texto JSON, zona horaria, confirmación y componentes base. No reproducen toda la plataforma.

El proyecto DX utiliza `force-app`, namespace vacío y API 65.0, sin org predeterminada. Salesforce CLI 2.158.7 se utilizó históricamente para conversión local y operaciones remotas separadas. La conversión usa una carpeta temporal nueva no oculta; no acredita compilación o seguridad efectiva. [Procedimiento](INSTALACION.md#comprobación-local).

## Destino histórico

Developer Edition compartida con renovaciones. Organización y cuenta técnica fueron contrastadas con un registro privado; un alias por sí solo no acredita la identidad. Autenticaciones, identificadores privados y auxiliares de conexión no son requisitos públicos de instalación.

Último inventario del 30/11/2026: Salesforce 4/4 licencias usadas y Platform 3/6. A, B y coordinación usan el perfil mínimo, están activos y sin rol. Nueve asignaciones explícitas y cinco pertenencias; `RunReports=false`, `Login As=false` y `SecuritySettings` original. Roles temporales retirados, sesiones delegadas cerradas y sesión técnica recuperada. La actualización editorial no ha vuelto a comprobar remotamente estos datos.

No se modifican herramientas globales, credenciales, sesiones o configuración. La org y sus datos/permisos quedan fuera del trabajo local. Los errores históricos de metadatos, preparación y herramientas se conservan en los [13 JSON](STATUS.md#evidencias-históricas) y las fuentes de sus commits.
