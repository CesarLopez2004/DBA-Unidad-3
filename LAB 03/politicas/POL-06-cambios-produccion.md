# POL-06 — Cambios en producción

- **Objetivo:** Prevenir modificaciones no autorizadas, caídas del servicio o alteraciones silenciosas en la estructura, privilegios o controles de auditoría del ambiente productivo.
- **Alcance:** Todo cambio de estructura (DDL), privilegios (`GRANT`/`REVOKE`), configuración del motor o disparadores en el ambiente de **producción** (definido en la Unidad I como el entorno donde operan los datos reales del negocio, separado de los ambientes de **desarrollo** y **pruebas**).
- **Regla:** Antes de aplicar un cambio en producción, debe existir un folio aprobado en `gobierno.solicitudes_cambio` con ventana definida y haber sido validado previamente en desarrollo y pruebas. Durante la ventana, el DBA ejecuta únicamente las sentencias aprobadas sin desactivar controles de auditoría; después del cambio, Auditoría Interna concilia mensualmente las sentencias DDL/DCL de la bitácora contra los folios aprobados.
- **Responsable:** Decide: Comité de cambios (aprueba el folio) y Propietario del dato (valida impacto). Ejecuta: DBA. Concilia: Auditoría Interna (persona distinta a quien ejecutó el cambio).
- **Excepciones:** Cambios de emergencia por vulnerabilidad crítica o caída del servicio requieren aprobación expedita de Gerencia de TI y registro retroactivo en `gobierno.solicitudes_cambio` dentro de las 24 horas siguientes.
- **Evidencia:** Tabla `gobierno.solicitudes_cambio` (`sql/04-registro-cambios.sql`), líneas DDL/DCL de `evidencias/E5-bitacora-postgresql.log` y tabla de conciliación (`evidencias/06-conciliacion.md`).
- **Revisión:** Semestral, o tras detectar cualquier cambio no autorizado en conciliación.
