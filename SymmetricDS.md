# SymmetricDS


1. [Instalación](#Instalacion)
2. [Control de datos](#control-de-datos)


---
## Configuración
---

## Instalación

> Instalar [JDK 17](https://www.oracle.com/mx/java/technologies/downloads/#jdk17-windows) 
> [Uninstall Java Versions Tool](https://www.java.com/en/download/uninstalltool.jsp)

``` bash
bin\Sym_Service.bat install
```

``` bash
bin\Sym_Service.bat uninstall
```
>Es necesario iniciar la consola como administrador



### Iniciar o detener el servicio

``` bash
bin\Sym_Service.bat start
bin\Sym_Service.bat stop
bin\sym_service.bat restart
```

### Regenerar Triggers

``` bash
bin\symadmin --engine <nombre_del_motor> rebuild-triggers
```
El comando `rebuild-triggers` regenera los triggers en un nodo de symmetricds (una base de datos sql server), se utiliza normalmente cuando hay cambios en los esquemas de las tablas. 
###### *solo en las nuevas versiones

### Enviar cambios en triggers a los nodos

``` bash
bin\symadmin --engine <nodename> sync-triggers
```
El comando `sync-triggers` envía los cambios a los nodos esclavos cuando hay cambios en los triggers.
### Enviar cambios en el esquema

```
bin\symadmin --engine corp-000 send-schema --node-group store
```

### Encriptar texto para usar en los archivos de configuración [(Manual 6.3 Encrypted Passwords)](https://symmetricds.sourceforge.net/doc/3.15/html/user-guide.html#_encrypted_passwords)

```
symadmin encrypt-text "text-to-encrypt"
```
>El texto a encriptar debe de tener entrecomillado doble

La segunda opción es ejecutar el comando sin argumento
```
symadmin encrypt-text
Enter Text:
```

El texto encriptado inicia con el prefino "enc:" para diferenciarlo del texto plano



## Adicionales

Propiedad que permite ejecutar un script posterior al registro del nodo, no reemplaza el script de carga inicial de symmetricds, sino que los ejecuta como un adicional.
```
auto.config.registration.svr.sql.script
```

### Eliminar datos en el destino cuando se realiza la carga inicial

```
initial.load.delete.first
```


Eliminar los registros usando un script presonalizado
```
initial.load.delete.first.sql
```
Default: delete from %s


### Frecuencia con la que el job **PUSH** se ejecutará
```
job.push.period.time.ms
```
Default: 10000

### Frecuencia con la que el job **PULL** se ejecutará
```
job.pull.period.time.ms
```
Default: 10000

