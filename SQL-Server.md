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


## Configurar Database Mail con Gmail en SQL Server

### Verificar requisitos previos

* **Servicio SQL Server Agent** debe estar iniciado.

* Tener **Database Mail habilitado**:

``` sql
EXEC sp_configure 'show advanced options', 1;
RECONFIGURE;
EXEC sp_configure 'Database Mail XPs', 1;
RECONFIGURE;
```

- - -

### Crear un **Perfil de Database Mail**

En SQL Server Management Studio (SSMS):

1. Ir a **Management → Database Mail → Configure Database Mail**.
2. Elegir **“Set up Database Mail”**.
3. Crear un **perfil** (ej: `GmailProfile`).
4. Agregar una **cuenta SMTP**:
   * Nombre de cuenta: `MiCuentaGmail`
   * Dirección de correo: `tunombre@gmail.com`
   * Servidor SMTP: `smtp.gmail.com`
   * Puerto: `587`
   * Autenticación:
     * Usuario: `tunombre@gmail.com`
     * Contraseña: **Contraseña de aplicación** (no la normal).
   * Usar SSL habilitado.

- - -

### Habilitar "Contraseña de aplicación" en Google

> Gmail **ya no permite "Menos aplicaciones seguras"**.\

Necesitas:
1. Tener **2FA (verificación en dos pasos)** activado en tu cuenta de Google.
2. Ir a **Seguridad → Contraseñas de aplicaciones** en tu cuenta.
3. Crear una contraseña para "Correo" en "Otro (nombre personalizado)" → Ej: _SQLServerMail_.
4. Google te dará una clave de 16 dígitos (ejemplo: `abcd efgh ijkl mnop`).

Esa es la contraseña que se usa en SQL Server Database Mail.

- - -

### Establecer perfil predeterminado

En el asistente, marca el perfil `GmailProfile` como **predeterminado**.
- - -

### Probar envío de correo

``` sql
EXEC msdb.dbo.sp_send_dbmail
    @profile_name = 'GmailProfile',
    @recipients = 'destinatario@dominio.com',
    @subject = 'Prueba de Database Mail con Gmail',
    @body = '¡Hola! Esto es una prueba desde SQL Server.';
```
---
### Posibles problemas y soluciones

* **Error de autenticación** → usar contraseña de aplicación, no la normal.
* **Firewall bloqueando puerto 587** → habilitar salida SMTP en el servidor.
* **SSMS muestra “The mail could not be sent to the recipients”** → revisar `msdb.dbo.sysmail_event_log`.
* **SSL/TLS** → Gmail requiere TLS en puerto 587.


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

