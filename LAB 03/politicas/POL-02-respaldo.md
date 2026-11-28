# POL-02 — Respaldo de bases de datos

- **Objetivo:** Reducir el riesgo de pérdida permanente de información comercial o de trazabilidad ante fallas técnicas, corrupción de datos o errores humanos.
- **Alcance:** Base de datos `comercial` en PostgreSQL 16 (esquemas `public`, `auditoria`, `gobierno`) y MongoDB 7 (`comercial` y `auditoria`) en el ambiente de producción.
- **Regla:** Se debe generar un respaldo completo diario de las bases de datos de producción y almacenarlo en una ubicación externa independiente del servidor de origen. Mensualmente, el DBA debe ejecutar una prueba de restauración en un ambiente aislado de pruebas para verificar la integridad y utilidad del respaldo. El procedimiento técnico se definirá en la Unidad V.
- **Responsable:** Decide: Gerencia Comercial (define criticidad y frecuencia) y Gerencia de TI. Ejecuta y verifica: DBA, con supervisión trimestral de Auditoría Interna.
- **Excepciones:** La omisión de un respaldo diario solo se acepta por mantenimiento mayor programado y aprobado previamente por el Comité de cambios, debiendo ejecutarse un respaldo manual inmediatamente antes y después de la ventana.
- **Evidencia:** Bitácora de ejecución de respaldos, hashes de integridad y actas de pruebas mensuales de verificación *(hoy no existen en los LAB-01 a LAB-03; se implementarán en la Unidad V).*
- **Revisión:** Anual, o tras cualquier incidente de pérdida de datos o cambio de arquitectura.
