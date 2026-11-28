# Expediente de auditoría interna — Base comercial

## 1. Alcance

- **Organización:** Comercializadora Norte S.A. de C.V.
- **Sistemas revisados:**
  - **PostgreSQL 16** (`<nombre-servidor-o-contenedor-pg>`, despliegue en `<Docker / instalación local>`): base de datos `comercial` (esquemas `public`, `auditoria`, `dba`, `gobierno`).
  - **MongoDB 7 Community** (`<nombre-servidor-o-contenedor-mongo>`, despliegue en `<Docker / instalación local>`): bases `comercial` (`clientes`, `system.profile`) y `auditoria` (`instantaneas_privilegios`).
- **Periodo revisado:** Del `<fecha_inicio_LAB01>` al `<fecha_fin_LAB03>`.
- **Responsable de integración del expediente:** `<Tu nombre completo>` (Custodio / DBA).
- **Solicitante:** Área de Auditoría Interna (requerimientos A1 a A6).

---

## 2. Configuración de auditoría (A3)

### PostgreSQL 16 (LAB-01)
- **Bitácora del servidor:** Colector activo (`logging_collector = on`), registro de conexiones y desconexiones (`log_connections = on`, `log_disconnections = on`), registro de modificaciones y estructura (`log_statement = 'mod'`), prefijo con fecha, usuario, base y aplicación (`log_line_prefix`). **Evidencia:** `evidencias/E1-configuracion-registro.txt`.
- **Auditoría a nivel de dato:** Disparador `trg_auditoria_clientes` habilitado (`tgenabled = O`) sobre `public.clientes`, que inserta cada `INSERT`, `UPDATE` y `DELETE` en `auditoria.cambios_clientes`. **Evidencia:** `evidencias/E3-disparadores.txt` y muestra de metadatos en `evidencias/E4-muestra-auditoria.txt`.
- **Privilegios vigentes:** Revisión de permisos sobre tablas en `public`. **Evidencia:** `evidencias/E2-privilegios.txt`.

### MongoDB 7 Community (LAB-02)
- **Bitácora de `mongod` y perfilador:** Configuración de registro de eventos del servidor y perfilado de operaciones en `comercial.system.profile` (colección limitada de 1 MB).
- **Trazabilidad de privilegios:** Instantáneas periódicas almacenadas en `auditoria.instantaneas_privilegios` ante la ausencia de auditoría nativa en la edición Community.
- **Evidencia:** `evidencias/E6-mongodb/bitacora-mongod.log`, `evidencias/E6-mongodb/system-profile.json` y `evidencias/E6-mongodb/09-comparacion.md`.

---

## 3. Bitácora interpretada (A3, A5)

A continuación se interpretan tres eventos relevantes extraídos de `evidencias/E5-bitacora-postgresql.log` y `auditoria.cambios_clientes`:

### Evento 1 — Modificación del RFC de María García (Incidente del LAB-01)
- **Quién:** `<usuario_sesion, ej. app_ventas o soporte_ana>` (aplicación: `<aplicacion>`).
- **Cuándo:** `<fecha y hora exacta de tu bitácora / auditoria.cambios_clientes>`.
- **Desde dónde:** `<host / IP o local>`.
- **Qué ocurrió:** Se ejecutó un `UPDATE` sobre `public.clientes` modificando el RFC del registro correspondiente a María García.
- **Tipo de evento:** Modificación de dato personal sensible (DML).
- **Qué prueba:** Demuestra trazabilidad completa (quién, cuándo y valor anterior/posterior) gracias al disparador `trg_auditoria_clientes` (`evidencias/E4-muestra-auditoria.txt`) y a `log_statement = 'mod'` (`evidencias/E5-bitacora-postgresql.log`, línea `<num>`). Permite a Gerencia Comercial validar si el cambio fue legítimo.

### Evento 2 — Intento y ejecución de desactivación del disparador de auditoría
- **Quién:** Primero `app_ventas` (rechazado) y posteriormente `postgres` (ejecutado).
- **Cuándo:** `<fecha y hora exacta>`.
- **Desde dónde:** `<host / IP o local>`.
- **Qué ocurrió:** `app_ventas` intentó ejecutar `ALTER TABLE clientes DISABLE TRIGGER trg_auditoria_clientes` y el motor lo bloqueó; segundos después, el superusuario `postgres` ejecutó la misma sentencia y desactivó el disparador sin folio de cambio, reactivándolo posteriormente.
- **Tipo de evento:** Manipulación de control de auditoría (DDL no autorizado).
- **Qué prueba:** Prueba que el control preventivo bloquea a usuarios de aplicación, pero que un superusuario puede abrir una ventana ciega en la auditoría de datos (`evidencias/E5-bitacora-postgresql.log`, líneas `<num1>` y `<num2>`; conciliado en `evidencias/06-conciliacion.md`).

### Evento 3 — Cambio estructural autorizado en ventana (`CAM-2026-014`)
- **Quién:** `postgres`.
- **Cuándo:** `<fecha y hora exacta>`.
- **Desde dónde:** `<host / IP o local>`.
- **Qué ocurrió:** Se ejecutó `ALTER TABLE clientes ADD COLUMN canal_alta VARCHAR(20);` y se documentó con `COMMENT`.
- **Tipo de evento:** Cambio estructural autorizado (DDL).
- **Qué prueba:** Demuestra cumplimiento de `POL-06`: el cambio cuenta con folio aprobado (`CAM-2026-014`) en `gobierno.solicitudes_cambio` y se ejecutó dentro de la ventana autorizada (`evidencias/E5-bitacora-postgresql.log`, línea `<num>`; conciliado en `evidencias/06-conciliacion.md`).

---

## 4. Elementos de gobierno (A1, A2)

- **Responsables (Propietario, Custodio, Usuarios):** Definidos con segregación de funciones entre quien opera `clientes` (Gerencia Comercial) y quien gobierna la auditoría (Auditoría Interna / Seguridad). **Evidencia:** `evidencias/02-responsables.md`.
- **Catálogo mínimo de datos:** Inventario de 5 conjuntos de datos (`CAT-01` a `CAT-05`) integrando PostgreSQL 16 y MongoDB 7 con ubicación, propietario, custodio, clasificación y conservación. **Evidencia:** `evidencias/04-catalogo.md` y `sql/03-inventario-tablas.sql`.
- **Diccionario de datos operativo:** Metadatos técnicos y significado de negocio documentados directamente en PostgreSQL mediante `COMMENT` y complementados con clasificación, finalidad, controles y reglas de calidad. **Evidencia:** `sql/02-comentarios-diccionario.sql`, `evidencias/diccionario-clientes.csv` y `evidencias/03-diccionario.md`.

---

## 5. Conservación (A3)

Se estableció un criterio de conservación diferenciado para los 7 tipos de registros (accesos, privilegios/DDL, modificaciones `mod`, `auditoria.cambios_clientes`, bitácora `mongod`, `system.profile` e instantáneas de privilegios), priorizando mayor retención (2 años) para cambios de privilegios y estructura, y señalando los plazos sujetos a validación jurídica ante el conflicto entre retención de auditoría y eliminación de datos personales.
- **Control de integridad:** Exportación a repositorio externo con hash SHA-256.
- **Evidencia:** `evidencias/05-conservacion.md` y `evidencias/E5-bitacora-postgresql.sha256`.

---

## 6. Políticas (A4)

Se redactaron seis políticas prácticas coherentes entre sí, con reglas verificables, responsables, excepciones y evidencias asociadas:

| ID | Política | Archivo | Evidencia principal |
|---|---|---|---|
| `POL-01` | Acceso a bases de datos | `politicas/POL-01-acceso.md` | `E2-privilegios.txt`, `E5-bitacora-postgresql.log`, `E6-mongodb/` |
| `POL-02` | Respaldo de bases de datos | `politicas/POL-02-respaldo.md` | Procedimiento técnico y bitácoras pendientes para Unidad V |
| `POL-03` | Retención de datos y bitácoras | `politicas/POL-03-retencion.md` | `05-conservacion.md`, `E5-bitacora-postgresql.sha256` |
| `POL-04` | Restauración de bases de datos | `politicas/POL-04-restauracion.md` | `gobierno.solicitudes_cambio` (`04-registro-cambios.sql`); procedimiento en Unidad V |
| `POL-05` | Uso de datos sensibles | `politicas/POL-05-datos-sensibles.md` | `03-diccionario.md`, `E3-disparadores.txt`, `E4-muestra-auditoria.txt` |
| `POL-06` | Cambios en producción | `politicas/POL-06-cambios-produccion.md` | `04-registro-cambios.sql`, `06-conciliacion.md`, `E5-bitacora-postgresql.log` |

---

## 7. Conciliación de cambios (A5)

Se compararon las sentencias DDL y DCL (`CREATE`, `ALTER`, `DROP`, `GRANT`, `REVOKE`) registradas en `dba.bitacora` contra `gobierno.solicitudes_cambio`:
- **Cambios autorizados con folio:** 1 (`CAM-2026-014`, ejecutado en ventana).
- **Cambios sin folio:** Cambios de configuración inicial previos a `POL-06` y eventos críticos de seguridad (creación de `rol_temporal` con contraseña expuesta y desactivación del disparador `trg_auditoria_clientes`).
- **Hueco declarado:** La creación de `dba.bitacora` no aparece por haberse ejecutado cuando `log_statement` era `none`.
- **Evidencia:** `evidencias/06-conciliacion.md` y `sql/04-registro-cambios.sql`.

---

## 8. Hallazgos

| ID | Hallazgo | Fuente | Severidad | Impacto | Recomendación | Decisión requerida de |
|---|---|---|---|---|---|---|
| `H-01` | Desactivación no autorizada del disparador `trg_auditoria_clientes` por `postgres` e intento previo por `app_ventas` | `06-conciliacion.md`, `E5-bitacora-postgresql.log` | **Alta** | Pérdida de integridad de la auditoría de datos (ventana ciega) | Restringir uso de superusuario, enviar bitácoras a servidor externo en tiempo real e investigar intento de `app_ventas` | Auditoría Interna y Gerencia de TI |
| `H-02` | Exposición de contraseña en texto claro (`CREATE ROLE rol_temporal ...`) en la bitácora de PostgreSQL | `E5-bitacora-postgresql.log`, `06-conciliacion.md` | **Alta** | Compromiso de credenciales si la bitácora se filtra | Eliminar `rol_temporal`, rotar credenciales, restringir lectura de bitácoras y prohibir contraseñas en texto claro en DDL | Gerencia de TI / Seguridad |
| `H-03` | Problemas de calidad en `public.clientes` (correo duplicado, RFC incompleto/nulo, correo inválido, edad negativa) | `01-calidad.md`, `01-verificaciones-calidad.sql` | **Media** | Errores de facturación, duplicidad de clientes y reportes incorrectos | Escalar corrección de registros al propietario y aprobar restricciones `UNIQUE` y `CHECK` vía `POL-06` | Gerencia Comercial y Comité de cambios |
| `H-04` | Cambios de privilegios y estructura previos sin folio de autorización | `06-conciliacion.md` | **Media** | Falta de trazabilidad formal de autorización previa a `POL-06` | Ratificar línea base de privilegios y exigir folio obligatorio para todo cambio futuro | Comité de cambios y Gerencia Comercial |
| `H-05` | Brecha temporal sin registro (`log_statement = 'none'` al inicio) y ausencia de respaldos verificados (`POL-02`) | `06-conciliacion.md`, `POL-02-respaldo.md` | **Media** | Imposibilidad de auditar acciones iniciales; riesgo de pérdida de datos | Mantener `log_statement = 'mod'` permanente e implementar respaldos y pruebas en Unidad V | Gerencia de TI y Auditoría Interna |

---

## 9. Limitaciones conocidas y riesgos aceptados (A6)

| Limitación | Verificado vs. Documentado | Riesgo asociado | Quién debe aceptar formalmente el riesgo |
|---|---|---|---|
| **MongoDB 7 Community sin auditoría nativa** *(la auditoría nativa existe en MongoDB Enterprise, documentada pero no practicada)* | Verificado en LAB-02; Enterprise solo documentado | No hay registro nativo inmutable de accesos y cambios de privilegios en MongoDB; `system.profile` se sobrescribe al llenar 1 MB | Gerencia de TI y Auditoría Interna (mientras se mantenga la edición Community) |
| **Lecturas (`SELECT`) no auditadas en PostgreSQL** *(requiere `pgaudit` o `log_statement = 'all'`, documentado pero no practicado)* | Verificado en LAB-01 (`log_statement = 'mod'`) | Un usuario autorizado podría consultar masivamente datos personales sin dejar rastro por consulta | Gerencia Comercial (propietario del dato) y Oficial de Seguridad |
| **El superusuario (`postgres`) puede desactivar disparadores o alterar configuración local** | Verificado en LAB-01 (Act. 14) y LAB-03 (Act. 7) | Posible evasión de controles internos si no existe envío externo en tiempo real ni segregación de alertas | Gerencia de TI y Auditoría Interna |
| **Respaldos y restauraciones aún sin procedimiento técnico implementado** | Documentado en `POL-02` y `POL-04` (pendiente para Unidad V) | Exposición temporal ante pérdida de datos hasta completar la Unidad V | Gerencia de TI |

---

## 10. Índice de evidencias

| Archivo | Descripción | Hash SHA-256 |
|---|---|---|
| `sql/01-verificaciones-calidad.sql` | Consultas de detección de calidad en `clientes` | N/A |
| `sql/02-comentarios-diccionario.sql` | Documentación con `COMMENT` y consulta de diccionario | N/A |
| `sql/03-inventario-tablas.sql` | Inventario técnico de tablas (`pg_class`) | N/A |
| `sql/04-registro-cambios.sql` | Esquema `gobierno.solicitudes_cambio` y consulta de conciliación | N/A |
| `politicas/POL-01-acceso.md` a `POL-06-cambios-produccion.md` | Seis políticas prácticas de datos | N/A |
| `evidencias/01-calidad.md` a `06-conciliacion.md` | Documentos de hallazgos, responsables, diccionario, catálogo, conservación y conciliación | N/A |
| `evidencias/diccionario-clientes.csv` | Exportación CSV del diccionario operativo | N/A |
| `evidencias/E1-configuracion-registro.txt` | Configuración vigente de registro en PostgreSQL | N/A |
| `evidencias/E2-privilegios.txt` | Privilegios vigentes sobre tablas | N/A |
| `evidencias/E3-disparadores.txt` | Estado del disparador `trg_auditoria_clientes` | N/A |
| `evidencias/E4-muestra-auditoria.txt` | Muestra de metadatos de `auditoria.cambios_clientes` | N/A |
| `evidencias/E5-bitacora-postgresql.log` | Bitácora exportada y sanitizada (`<REDACTED>`) | Ver `evidencias/E5-bitacora-postgresql.sha256` (`<pega_tu_hash>`) |
| `evidencias/E6-mongodb/bitacora-mongod.log` | Bitácora de MongoDB (LAB-02) | `<pega_tu_hash_LAB02>` |
| `evidencias/E6-mongodb/system-profile.json` | Exportación de `system.profile` (LAB-02) | `<pega_tu_hash_LAB02>` |
| `evidencias/E6-mongodb/09-comparacion.md` | Comparación PostgreSQL vs. MongoDB (LAB-02) | N/A |
