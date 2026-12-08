# Estado del proyecto

## Estado vigente

V1 aceptada como demostración el 30/11/2026 sobre `4ce2c9e87fe85c6bdb49d1306a9879b82c9422af`. Los 25 criterios mantienen dos excepciones: AC-07 inconcluso y AC-23 sin ensayo concurrente. AC-22 y AC-24 demostrados. No se declara aptitud productiva. [Matriz](ACEPTACION.md) y [entrega](ENTREGA-V1.md).

La base publicada de la revisión editorial es `a078fc4d6ef790893019bf5a1e412bb95127f4dc`. El mantenimiento modifica etiquetas, usuarios ficticios de pruebas y documentación local; conserva contratos, lógica, identificadores instalados, miembros de manifiestos y evidencias. No modifica la org compartida con renovaciones, ni realiza staging, commits o publicación.

## Comprobación local del 08/12/2026

Árbol inicial limpio en `main`, remoto `AlexC-0/registro-dedicacion-salesforce` y HEAD coincidente con la base publicada. Node 24.13.0 y npm 11.6.2: `npm ci` completado (419 paquetes, avisos de obsolescencia transitiva); cuatro suites y 92 pruebas aprobadas antes y después de la edición. Lockfile y configuración Jest conservados.

Contraste local: 62 XML válidos, ocho manifiestos con 45 referencias resueltas y miembros conservados, 110 enlaces/anclas y 14 referencias `commit:ruta` válidos. Los 13 JSON coinciden byte a byte con la base. Servicios, triggers, HTML/JS/CSS, fixtures y consumidores LWC permanecen idénticos; las dos suites Apex solo cambian literales de identidad ficticia y permisos exclusivos de tests. Sus seis roles y escenarios se conservan; no se han compilado ni ejecutado de nuevo en Salesforce.

Dos comprobaciones DOM temporales adicionales pasaron: títulos y muestra semanal; nombres, histórico y subtotales de consulta. No añaden suites permanentes ni sustituyen comprobación funcional en Salesforce. Las etiquetas de metadatos se comprobaron en XML y en el paquete convertido, sin afirmar una nueva observación en la org.

Salesforce CLI 2.158.7 convirtió localmente el paquete completo con API 65.0: 64 miembros. El proceso mostró avisos de acceso al inventario de procesos de Windows, pero devolvió estado 0. No hubo conexión remota. `git diff --check` satisfactorio; índice e historial sin modificar.

## Último estado remoto histórico

Tres proyectos, cinco cabeceras, seis líneas activas y tres eliminadas; revisiones y papelera conservadas. Nueve asignaciones, cinco pertenencias, `RunReports=false`; informe estándar instalado sin habilitación. Roles originales y `SecuritySettings` restaurados, `Login As=false`, sesión técnica verificada y sesiones delegadas/interceptores retirados. Renovaciones: 432 registros y cuatro comparticiones manuales sin diferencias en el inventario acotado. No se ha vuelto a comprobar remotamente.

AC-07: un intento total de tres, cero nuevos, máximo dos restantes. AC-23: cero de tres, detenido antes de fixtures. El observador ampliado ejecutó dos lecturas sin conseguir anclaje temporal común de servidor. No confundir transporte HTTP con concurrencia Apex.

## Resultados técnicos históricos

- Modelo y acceso instalados; se conservan rechazos de literales de casilla antes de aceptar `Verdadero`/`Falso`.
- Guardado: 18 Apex aislados, cobertura histórica 276/282 del servicio y 100 % de triggers; rollback observado después de escritura. Sin datos persistentes de tests.
- Cliente: 48 Jest iniciales; corrección decimal, 49; corrección del descarte antes de lectura fallida, 57, con regresiones fallidas antes de corregir.
- Consulta: 4 suites y 92 Jest; validación y despliegue con 26 Apex cada uno. Corrección posterior del contador: 35 Jest de consulta, NoTestRun remoto y cinco fuentes coincidentes.
- Sesiones reales: registro, revisión, ámbito, histórico, consulta, teclado básico, pérdida de respuesta y aislamiento jerárquico. Los ensayos concurrentes no están demostrados.

Los resultados Apex son históricos. Jest local y conversión local se informan por separado; no equivalen a compilación remota, instalación limpia, auditoría completa de accesibilidad o pruebas de rendimiento.

## Evidencias históricas

Los siguientes **13 JSON conservan sus rutas y bytes**. Las huellas de esta tabla son SHA-256 de los archivos completos; las huellas de fuentes contenidas en cada JSON conservan sus normalizaciones originales y no describen las fuentes editoriales actuales.

| Evidencia | SHA-256 del JSON | Base declarada en la evidencia |
|---|---|---|
| [AC-07-DIAGNOSTICO](evidencias/AC-07-DIAGNOSTICO.json) | `21fcebe296226aecdbcb4400a0d747721893988a8e92e96e0f7648415cc6f55e` | `865cfba26be517278be289370ae144f0e8d9c97d` |
| [AC-07](evidencias/AC-07.json) | `e3d95e670293eb5cae672287e489aad869fde37039546766ef1352df784962cd` | `3c96fc2f49538b2ece5e94f570df9499988e79cc` |
| [AC-22](evidencias/AC-22.json) | `3c0867731c2867fbffaa00d9001df72b2d13db4e8808d069048a2946aa9d7cf7` | `81e91ce43674a947cef25ec72753ca22bc394497` |
| [Instalación del modelo](evidencias/FASE-1B.json) | `1ca6898ffef2a00b424c0a2699d3a9caa8042229c17ac39621302f72a9b3252c` | `50354b06ffd6c9d11fb8ec1afebb10b49df47214` |
| [Guardado y defensas](evidencias/FASE-2A.json) | `045da83f580226efa745d77025f7089d2848fa4218b4d8efba63f7d4c8e1e0ec` | `816b8d13e83b08686e5ce747a17d17e5eff8fc51` |
| [Cliente semanal](evidencias/FASE-3A.json) | `65afb957da4152c96498bf72e94660e95762002e010496152f233725e5b22102` | `3551770c424bd26a06864db3398e7ced04877e55` |
| [Habilitación funcional](evidencias/FASE-3B.json) | `6b8b30e896de345f72123865e63a31cfcf6bf8c5ce529f1c274e1e2f93aed58a` | `20a9be9e9847d36732acc092e09afae2bbcd483b` |
| [Actualización tras descarte](evidencias/FASE-4-ACTUALIZACION-FALLIDA.json) | `106292a21d7a709484e84898b6f0121840dffc1cc7925d71cbc046be20f1fe8f` | `9f259d665671814964ef9a762f4a4c83c28284e8` |
| [Informe estándar y decimal](evidencias/FASE-4.json) | `f557ad94faeb4befe62fe84459fb25cb23fe97d91fb362dd304eaa2dd4edd432` | `00d731463fca5567a4ea01cbaebb23895c1e5d11` |
| [Implementación de consulta](evidencias/FASE-4B.json) | `9279e1dce77c3446f58ba990c0e7ecec5d27cd9bec089309bbe37792ab72a1cc` | `14dc47a8b68a4b1d062ed11a8ac3bc13b07d4edf` |
| [Validación de consulta](evidencias/FASE-4C.json) | `1a4ca159de8874fe2aa3881ae22c6463bef1d3d058725ddcdb28aee63021a70e` | `24f84c942ee178d3aa87a8489687be157c125a0d` |
| [Contador de consulta](evidencias/REVISION-F4C-01.json) | `707cc2378e695fc43ad7a90d5f85af6b365bd38ab16235fd7e489af84ccf7a3e` | `c454daa9418f69e4e46b47546ea9d98a4ea43709` |
| [Validación final](evidencias/VALIDACION-FINAL.json) | `3e8b8a23542b0ae52c7d91a71d73c0cddef498b4fd5b35e49201a9895713a9bb` | `ebe9a62d8342f797fd249fb22dff5777632f2a05` |

`VALIDACION-FINAL.json` conserva el estado de aceptación abierta de su corte anterior al cierre documental. No reinterpretarlo como estado vigente ni modificarlo para introducir etiquetas actuales.

## Reproducción de rutas anteriores

Los nombres de archivo históricos dentro de evidencias y referencias `commit:ruta` son necesarios para reproducirlas. La base declarada en cada JSON identifica las fuentes previas a su operación; no atribuirle automáticamente las huellas de una corrección posterior. Para recuperar las guías y selecciones exactamente como quedaron publicadas antes de la edición:

~~~sh
git show a078fc4d6ef790893019bf5a1e412bb95127f4dc:docs/INSTALACION.md
git show a078fc4d6ef790893019bf5a1e412bb95127f4dc:docs/STATUS.md
~~~

| Ruta actual | Referencia histórica de contenido |
|---|---|
| `manifest/modelo-acceso.xml` | `a078fc4d6ef790893019bf5a1e412bb95127f4dc:manifest/fase-1a.xml` |
| `manifest/servicio-guardado.xml` | `a078fc4d6ef790893019bf5a1e412bb95127f4dc:manifest/fase-2a.xml` |
| `manifest/dedicacion-semanal.xml` | `a078fc4d6ef790893019bf5a1e412bb95127f4dc:manifest/fase-3a.xml` |
| `manifest/navegacion.xml` | `a078fc4d6ef790893019bf5a1e412bb95127f4dc:manifest/fase-3b.xml` |
| `manifest/informe-estandar.xml` | `a078fc4d6ef790893019bf5a1e412bb95127f4dc:manifest/fase-4.xml` |
| `manifest/consulta-dedicacion.xml` | `a078fc4d6ef790893019bf5a1e412bb95127f4dc:manifest/fase-4b.xml` |
| `manifest/actualizacion-cuadricula.xml` | `a078fc4d6ef790893019bf5a1e412bb95127f4dc:manifest/revision-fase-4.xml` |
| `manifest/contador-consulta.xml` | `a078fc4d6ef790893019bf5a1e412bb95127f4dc:manifest/revision-f4c-01.xml` |
| `docs/CONSULTA-IMPLEMENTACION.md` | `a078fc4d6ef790893019bf5a1e412bb95127f4dc:docs/FASE-4B.md` |
| `docs/CONSULTA-VALIDACION.md` | `a078fc4d6ef790893019bf5a1e412bb95127f4dc:docs/FASE-4C.md` |
| `docs/CONSULTA-CONTADOR.md` | `a078fc4d6ef790893019bf5a1e412bb95127f4dc:docs/REVISION-F4C-01.md` |
| `docs/RESPUESTA-PERDIDA-PROCEDIMIENTO.md` | `a078fc4d6ef790893019bf5a1e412bb95127f4dc:docs/BLOQUE-AC22.md` |

Las demás guías mantienen su ruta y su versión anterior se recupera con el mismo prefijo `a078fc4d6ef790893019bf5a1e412bb95127f4dc:`. Los miembros de los ocho manifiestos trasladados permanecen idénticos. No se reescriben el historial, los créditos legales ni las referencias técnicas legítimas.
