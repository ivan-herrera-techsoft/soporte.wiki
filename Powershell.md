## Instalar Powershell desde CMD

Ejecutar el siguiente comando desde la consola CMD
``` cmd
winget install --id Microsoft.Powershell --source winget
```
Este comando descargará e instalará la última versión de Ppwershell


## Crear Certificado SSL 

Para generar un certificado SSL para uso en pruebas usar el siguiente comando:

```bash
New-SelfSignedCertificate -DnsName "localhost" -CertStoreLocation "cert:\LocalMachine\My"
```

## Servicios de Windows

### Instalar
``` powershell
New-Service -Name "MiServicio" -BinaryPathName "C:\Rutas\Servicio.exe" -DisplayName "Mi Servicio Personalizado" -StartupType Automatic
```

### Desinstalar
```powershell
Remove-Service -Name "NombreDelServicio"
```

### Iniciar
```powershell
Start-Service -Name "NombreDelServicio"
```

### Buscar
```powershell
Get-Service -Name "NombreDelServicio"
```

### Reiniciar
```powershell
Restart-Service -Name "NombreDelServicio"
```

### Detener
```powershell
Stop-Service -Name "NombreDelServicio"
```
