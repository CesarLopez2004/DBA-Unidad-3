# POL-05 — Uso de datos sensibles y personales

- **Objetivo:** Proteger la confidencialidad e integridad de los datos personales de los clientes (nombre, correo, teléfono, RFC, edad, domicilio) y asegurar trazabilidad completa ante cualquier modificación.
- **Alcance:** Columnas clasificadas como dato personal en `public.clientes` (PostgreSQL), `comercial.clientes` (MongoDB), así como copias derivadas en `auditoria.cambios_clientes` y bitácoras.
- **Regla:** El acceso a datos personales se limita estrictamente a los roles con finalidad de negocio autorizada, utilizando vistas enmascaradas para áreas que no requieren el dato completo (como soporte). Toda modificación sobre `clientes` debe quedar registrada automáticamente en `auditoria.cambios_clientes` y las bitácoras con datos sensibles deben conservarse al menos 1 año (en coherencia con `POL-03`) y sanitizarse de credenciales antes de cualquier exportación.
- **Responsable:** Decide: Gerencia Comercial (propietario del dato) y Oficial de Seguridad / Auditoría Interna (controles). Ejecuta: DBA y responsables de aplicación.
- **Excepciones:** Acceso temporal a datos sin enmascarar para resolver un incidente específico requiere autorización escrita de Gerencia Comercial con fecha de expiración definida.
- **Evidencia:** Diccionario de datos con clasificación (`evidencias/03-diccionario.md` y `evidencias/diccionario-clientes.csv`), disparador activo (`evidencias/E3-disparadores.txt`), muestra de auditoría sin datos completos (`evidencias/E4-muestra-auditoria.txt`) y bitácora sanitizada (`evidencias/E5-bitacora-postgresql.log`).
- **Revisión:** Anual, o cuando se agreguen nuevas columnas con datos personales.
