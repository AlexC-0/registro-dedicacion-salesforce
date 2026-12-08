# Implementación de la consulta operativa

Resultado histórico del 25/11/2026 sobre `14dc47a8b68a4b1d062ed11a8ac3bc13b07d4edf`. LWC/Apex de solo lectura y permiso específico instalados. La demostración ordinaria se completó después en el [recorrido funcional](CONSULTA-VALIDACION.md); la V1 se aceptó el 30/11 con dos excepciones concurrentes.

`P07_InformeService.consultar` y `p07InformeDedicacion` mantienen el [contrato](ARQUITECTURA.md#contrato-de-consulta-operativa), ámbito y límite completo de 1.000 líneas. `P07_ConsultaInforme` añade clase/pestaña a las tres identidades, sin CRUD/FLS, API o RunReports. Nueve asignaciones totales; permiso estándar sin asignar.

| Comprobación histórica | Resultado |
|---|---|
| Jest | 4 suites, 92/92 pruebas |
| Apex aislado | 18 de guardado y 8 de consulta, 26/26 |
| Validación | `0Afg700000LJDjpCAH`, 7/7 componentes, 26/26 Apex |
| Despliegue | `0Afg700000LJEUbCAP`, 7/7 componentes, 26/26 Apex |
| Recuperación | `09Sg700000bktiXEAQ`, trece archivos contrastados |

Datos, papelera, revisiones, grupos y asignaciones previas conservados. Renovaciones: 432 registros y cuatro comparticiones manuales sin diferencias en el contraste acotado. `Login As=false`, `SecuritySettings` original. No hubo sesiones funcionales nuevas en esa instalación.

[Manifiesto actual](../manifest/consulta-dedicacion.xml), [evidencia original](evidencias/FASE-4B.json) y [reproducción histórica](STATUS.md#evidencias-históricas). Los resultados Apex de esta página son históricos, no ejecución del mantenimiento editorial.
