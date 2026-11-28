¿Por qué el gobierno de datos no es “burocracia” en el contexto del problema inicial de la unidad?
Porque sin responsables, reglas escritas ni inventarios, los controles técnicos (bitácoras y disparadores) quedan incompletos: te dicen qué pasó, pero no si estaba permitido ni quién debe decidir. Ante un incidente como el cambio indebido del RFC de un cliente, el gobierno práctico permite actuar rápido con autoridad clara en lugar de improvisar o dejar al DBA tomando decisiones de negocio que no le corresponden.

¿Qué diferencia hay entre el propietario técnico de una tabla en PostgreSQL y el propietario del dato?
El propietario técnico (relowner, como postgres) es un rol del motor que tiene control operativo y permisos para alterar la estructura o administrar el objeto físico. El propietario del dato (como Gerencia Comercial) es una figura organizacional que decide para qué se usa la información, quién puede acceder a ella, qué reglas de calidad aplican y cuándo puede corregirse o eliminarse.

¿Por qué una política sin evidencia no supera una auditoría?
Porque una auditoría no evalúa intenciones ni documentos en papel, sino controles que realmente funcionan. Escribir "revisamos los privilegios mensualmente" es solo una afirmación; sin un registro verificable (como líneas de bitácora, instantáneas de privilegios y un acta de conciliación), no existe prueba objetiva de que la regla se haya cumplido.

¿Qué parte del expediente sería la más difícil de mantener actualizada? ¿Cómo lo resolverías?
El catálogo, el diccionario operativo y la conciliación de cambios, ya que cambian cada vez que se agrega una columna, se crea un rol o se modifica una tabla en producción. Se resuelve integrando su actualización como paso obligatorio dentro del flujo de cambios (POL-06): ningún folio en gobierno.solicitudes_cambio se cierra hasta que el COMMENT esté en el motor, el catálogo refleje el objeto y la bitácora se concilie periódicamente de forma automatizada o programada.

¿Qué hallazgo de tu expediente tiene mayor impacto y por qué?
La desactivación no autorizada del disparador trg_auditoria_clientes por parte de postgres (H-01), porque compromete la integridad de toda la trazabilidad de datos personales. Mientras el disparador está apagado se abre una ventana ciega donde cualquier alteración en clientes desaparece del historial de auditoría, invalidando la confianza en el control. (De igual severidad crítica está H-02, la exposición de contraseñas en texto claro en la bitácora).

¿Por qué documentar una limitación es preferible a ocultarla ante una auditoría?
Porque una limitación documentada demuestra conocimiento del entorno, transparencia y gestión consciente del riesgo, permitiendo que la dirección o auditoría acepte formalmente ese riesgo o apruebe presupuesto para mitigarlo (por ejemplo, adoptar pgaudit o MongoDB Enterprise). Ocultarla destruye la credibilidad del equipo técnico, convierte una limitación técnica en un hallazgo grave de encubrimiento y deja a la organización expuesta sin saberlo.
