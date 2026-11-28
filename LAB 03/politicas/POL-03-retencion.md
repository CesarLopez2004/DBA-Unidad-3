# POL-03 — Retención de datos y bitácoras

- **Objetivo:** Garantizar la disponibilidad de evidencia para investigaciones y auditorías sin acumular copias innecesarias de datos personales que incumplan principios de minimización.
- **Alcance:** Datos personales de clientes, tabla `auditoria.cambios_clientes`, bitácoras de PostgreSQL y MongoDB, `system.profile` e instantáneas de privilegios en producción.
- **Regla:** Los registros de auditoría y bitácoras se conservan según los plazos definidos en el criterio de conservación (`evidencias/05-conservacion.md`): mínimo 2 años para cambios de privilegios y estructura (plazo a confirmar con el área jurídica), 1 año en línea para `auditoria.cambios_clientes` y accesos, y 30 días para `system.profile`. Al vencer el plazo, los archivos deben eliminarse de forma segura o anonimizarse en el caso de historiales con datos personales, dejando acta de la acción.
- **Responsable:** Decide: Área Jurídica y Auditoría Interna (plazos legales y de control) junto con el Propietario del dato. Ejecuta: DBA.
- **Excepciones:** Ante una investigación de incidente, litigio o auditoría en curso, Auditoría Interna o Jurídico pueden emitir una orden de retención legal (*legal hold*) que suspende la purga hasta el cierre formal del caso.
- **Evidencia:** Matriz de criterios de conservación (`evidencias/05-conservacion.md`), bitácoras exportadas con hash SHA-256 (`evidencias/E5-bitacora-postgresql.sha256` y `evidencias/E6-mongodb/`) y actas de eliminación/anonimización *(hoy no existen actas de purga).*
- **Revisión:** Anual, o cuando cambie la normativa aplicable en materia fiscal o de protección de datos personales.
