# Plan de Mantenimiento

## Actividades de Mantenimiento
* Respaldos Completo
* Respaldos Diferenciales
* Respaldos Transaccionales
* Mantenimiento de Indices
* Mantenimiento de Carpetas
* Mantenimiento de Estadisticas
* Mantenimiento de Logs operativos
* Mantenimoento de Logs de Sql Server
* Recompilación de Procedimientos
* Recompilación de Funciones


### Recomendaciones:
* Generar un respaldo completo cada 24 horas.
* Generar un respaldo diferencial cada 3 a 6 horas (Opcional).
* Generar un respaldo transaccional cada 5 a 15 minutos.
* Habilitar encriptación y checksum. (Advertencia: puede provocar overhead).
* Realizar pruebas de recuperación de respaldos por lo menos 1 vez al mes.
* Mantenimiento a los indices una vez por semana.
* Mantenimiento a carpetas 1 vez al día.
* Mantenimiento a estadisticas 1 vez por semana.
* Mantenimiento de logs 1 vez al día con retenciones de 15 a 7 días.
* Mantenimiento de logs de transacciones 1 vez al día.
* Truncamiento de logs de transacciones en cada actualización. 
* Recompilación de procedimientos cada semana o cada mes.
* Mover respaldos de bases de datos fuera del servidor de operaciones.
* Habilitar Alertas y servicio Database Mail.
* Crear alerta de vida.

### Comentarios
* Realizar respaldos de transacciones cada 15 minutos reduce la perdida de información en caso de desastre.
* Es importante que en cada actualización de esquema de base de datos (actualización de Pharmacy soft) y cargas iniciales de información, realizar tareas de mantenimiento en los logs de transacciones para evitar problemas de espacio en los discos duros.
* Los planes de mantenimiento cambian a medida que las tablas de base de datos incrementan su volumen, es por ello que es importante actualizar las tablas de estadisticas y dar mantenimiento a los indices.
* La alerta de vida es utilizada para comprobar que el servidor de sql server continua en funcionamiento y que el servicio de alertas esta operando.


# Índices y estadísticas

**Heurística práctica (por tabla/índice):**
* Fragmentación 5–30% y `page_count >= 1000` → **REORGANIZE**.
* ≥ 30% y `page_count >= 1000` → **REBUILD** (ONLINE si licencia lo permite).
* < 5% o `page_count < 1000` → omitir.
* Actualiza **estadísticas** después de reorganizar/rebuild grandes o si hubo >20% de cambios.
 
# Monitoreo y alertas (SQL Agent + DB Mail)
Activa alertas de:
* Severidad 19–25.
* Error 823/824/825 (I/O).
* Job failures.
* **Espacio en disco** (WMI/perfmon o herramienta externa).
* “Log reuse wait” prolongado.
* Tamaño del log creciendo anormalmente.
* Secundarias fuera de sync (AG).



# Database Mail

## Configuración

### Activación 

### Creación de alerta con cuentas google

### Creación de alerta con cuentas outlook

### Scripts útiles
Consultar correos fallidos.
``` sql
SELECT * 
FROM msdb.dbo.sysmail_faileditems;
```

Consultar cola de envios.
``` sql
EXEC sysmail_help_queue_sp @queue_type = 'mail';
```

Consultar correos enviados.
``` sql
SELECT * 
FROM msdb.dbo.sysmail_sentitems;
```

Consultar errores asociados.

``` sql
SELECT m.mailitem_id, m.subject, l.description, l.log_date
FROM msdb.dbo.sysmail_event_log l
INNER JOIN msdb.dbo.sysmail_allitems m
    ON l.mailitem_id = m.mailitem_id
ORDER BY l.log_date DESC;
```

# Alertas y Operadores

## Creación de Operadores

## Creación de Alertas

* Espacio en disco
* Crecimiento de log
* Errores

