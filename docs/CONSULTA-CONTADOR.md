# Contador de líneas de consulta

Corrección histórica del 30/11/2026 sobre `c454daa9418f69e4e46b47546ea9d98a4ea43709`: «línea» para uno y «líneas» para cero o múltiples. Getter y HTML conservan cantidades, minutos, contratos, filtros y estructura accesible. Sin cambios Apex, modelo, guardado o dependencias.

Las dos suites de consulta pasaron 35/35 pruebas con aserciones de 0/1/3 líneas. Validación `0Afg700000LqmdxCAB` y despliegue `0Afg700000LqmpFCAR`: Succeeded, 1/1 bundle, NoTestRun. Recuperación `09Sg700000cZVavEAG`: cinco archivos coincidentes tras normalizar CRLF/LF y salto final. Cero Apex nuevos y sin nueva sesión visual en Salesforce.

~~~sh
node node_modules/@salesforce/sfdx-lwc-jest/bin/sfdx-lwc-jest -- --runInBand --testPathPattern=p07InformeDedicacion
~~~

[Manifiesto](../manifest/contador-consulta.xml), [evidencia histórica](evidencias/REVISION-F4C-01.json) y [aceptación vigente](ACEPTACION.md). Inventarios, permisos, `RunReports=false` y `Login As=false` conservados. Los 92 Jest y 26 Apex de la implementación de consulta mantienen su fecha y alcance independientes.
