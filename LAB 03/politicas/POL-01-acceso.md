# POL-01 — Acceso a bases de datos

- **Objetivo:** Reducir el riesgo de accesos no autorizados, acumulación de privilegios innecesarios y fuga de datos personales.
- **Alcance:** Todos los usuarios humanos, cuentas de aplicación y roles en PostgreSQL 16 (`comercial`) y MongoDB 7 (`comercial`) en los ambientes de desarrollo, pruebas y producción.
- **Regla:** Toda solicitud de creación, modificación o revocación de accesos debe ser presentada por el jefe directo o responsable de aplicación y aprobada por el propietario del dato correspondiente bajo el principio de mínimo privilegio. El DBA ejecuta el cambio solo con aprobación registrada y, junto con Auditoría Interna, realiza una revisión trimestral de todos los privilegios vigentes para revocar cuentas inactivas o excesivas.
- **Responsable:** Decide: Propietario del dato (Gerencia Comercial para `clientes`; Auditoría Interna para objetos de auditoría y bitácoras). Ejecuta: DBA.
- **Excepciones:** Accesos de emergencia por caída crítica en producción pueden otorgarse temporalmente (máximo 24 horas) con autorización verbal o escrita de Gerencia de TI y regularización documental al siguiente día hábil.
- **Evidencia:** Líneas `statement: GRANT/REVOKE/CREATE ROLE` en `evidencias/E5-bitacora-postgresql.log`, matriz de privilegios vigentes (`evidencias/E2-privilegios.txt`), instantáneas de MongoDB (`auditoria.instantaneas_privilegios` en `evidencias/E6-mongodb/`) y acta de revisión trimestral *(hoy no existe un sistema formal de tickets de acceso; se registra como brecha).*
- **Revisión:** Anual, o cuando cambie la estructura de roles o motores de base de datos.
