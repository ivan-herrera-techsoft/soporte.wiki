
## Enlaces

* [Instalación Modulo IIS](https://learn.microsoft.com/es-es/iis/application-frameworks/scenario-build-an-aspnet-website-on-iis/configuring-step-1-install-iis-and-asp-net-modules)
* []()



## Topicos

* Crear un Site
* Crear una Aplicacion
* [Certificado Autofirmado](#certificado-autofirmado)
* Grupo de Aplicaciones
* Caracteristica WAV
* Habilitar PUT y DELETE en IIS
* Comprobacion de Aplicacion 


## Certificado Autofirmado

``` powershell
New-SelfSignedCertificate -DnsName "techsoft.com","localhost" -CertStoreLocation "Cert:\LocalMachine\My" -FriendlyName "CertificadoAutofirmado"
```



