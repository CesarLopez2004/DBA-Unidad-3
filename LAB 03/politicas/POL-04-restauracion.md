# POL-04 — Restauración de bases de datos

- **Objetivo:** Evitar la sobrescritura indebida de datos vigentes en producción, la pérdida de transacciones válidas o la exposición de datos personales en ambientes no autorizados.
- **Alcance:** Toda restauración total o parcial de las bases `comercial` (PostgreSQL 16 y MongoDB 7) hacia los ambientes de producción, pruebas o desarrollo.
- **Regla:** Ninguna restauración en producción puede ejecutarse sin autorización escrita del Propietario del dato y de Gerencia de TI, previa validación de que el respaldo está íntegro y de que se documentó el punto de recuperación. Si se restaura información de producción hacia pruebas o desarrollo, los datos personales deben enmascararse antes de otorgar acceso a usuarios no autorizados. El procedimiento técnico se definirá en la Unidad V.
- **Responsable:** Decide: Propietario del dato (Gerencia Comercial) y Gerencia de TI. Ejecuta: DBA.
- **Excepciones:** Ninguna para la autorización en producción; en emergencias críticas, la autorización puede otorgarse por canal inmediato (correo o mensajería oficial) y formalizarse en el registro de cambios en un plazo máximo de 24 horas.
- **Evidencia:** Solicitud aprobada en `gobierno.solicitudes_cambio` (`sql/04-registro-cambios.sql`), bitácora de eventos del servidor (`evidencias/E5-bitacora-postgresql.log`) y reporte de validación post-restauración *(hoy no existe un formato de reporte de restauración; se definirá en la Unidad V).*
- **Revisión:** Anual, o después de cada restauración ejecutada por incidente real.
