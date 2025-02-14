
## Enlaces

* [Instalación Modulo IIS](https://learn.microsoft.com/es-es/iis/application-frameworks/scenario-build-an-aspnet-website-on-iis/configuring-step-1-install-iis-and-asp-net-modules)
* []()



## Topicos

* [Versiones](#versiones)
* Crear un Site
* Crear una Aplicacion
* [Certificado Autofirmado](#certificado-autofirmado)
* Grupo de Aplicaciones
* Caracteristica WAV
* Habilitar PUT y DELETE en IIS
* Comprobacion de Aplicacion 


## Versiones

## Versiones


| Version                                        | Fecha de inicio | Fecha de finalización |
| ---------------------------------------------- | --------------: | --------------------: |
| IIS 10 on Windows Server 2019                  |     13 nov 2018 |            9 ene 2029 |
| IIS 10 on Windows Server (Semi-Annual Channel) |     17 oct 2017 |                       |
| IIS 10 on Windows Server 2016                  |     15 oct 2016 |           12 ene 2027 |
| IIS 10 on Windows 10 Pro                       |     29 jul 2015 |                       |
| IIS 10 on Windows 10, Enterprise and Education |     29 jul 2015 |                       |
| IIS 8.5 on Windows Server 2012 R2              |     25 nov 2013 |           10 oct 2023 |
| IIS 8.5 on Windows 8.1                         |     13 nov 2013 |           10 ene 2023 |
| IIS 8 on Windows Server 2012                   |     30 oct 2012 |           10 oct 2023 |
| IIS 7.5 on Windows 7\*                         |     22 oct 2009 |           14 ene 2020 |
| IIS 7.5 on Windows Server 2008 R2\*            |     22 oct 2009 |           14 ene 2020 |
| IIS 7.0 on Windows Server 2008\*               |      6 may 2008 |           14 ene 2020 |
| IIS 6.0 on Windows Server 2003                 |     28 may 2003 |           14 jul 2015 |


## Certificado Autofirmado
Inicie una consola de powershell en modo administrador y ejecute el siguiente comando:

``` powershell
New-SelfSignedCertificate -DnsName "techsoft.com","localhost" -CertStoreLocation "Cert:\LocalMachine\My" -FriendlyName "CertificadoAutofirmado"
```

### Confiar en el certificado

