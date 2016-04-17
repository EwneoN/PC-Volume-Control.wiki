# PC-Volume-Control
A small web service for controlling of the volume and default playback device of the hosting machine. Users are able to interact with the service via a Nancy Module which exposes a single page application with controls for setting the volume and default playback device. A JSON API is also exposed via the Nancy Module which exposes methods that allows other applications to interact with the service.

##Installation
As this application is a Windows service it will need to be installed in order to run. At this stage no installer project exists for this application so we will need to create the service manually. This can be done by using the sc command line program or by using the included Install.ps1 powershell script.

###Installation.ps1
This powershell script will run sc create for you. The script takes the following arguments:

1. serviceName -optional The name you wish to give the service, defaults to PC Volume Contoller.
1. displayName -optional The short name you wish to give the service, defaults to PC Volume Contoller.
1. user -optional The domain user you want the service to run under, defaults to Local System user.
1. password -optional The password for the provided user.

##Configuration
After you have installed the service you will need to configure it before it will run correctly. All configuration for how the service runs is stored in the app.config file (PC-Volume-Controller.exe.config). Every app setting in the config file is optional and has a correlating default value defined as a constant in the Constants.cs file. The app settings in the config file are as folows:

1. HttpProtocol - Should be either http or https. Defaults to http.
1. Host - Defaults to localhost.
1. RootPath - Defaults to /.
1. Port - Number only. Defaults to 80.
1. AutoCreateUrlReservations - true or false. Defaults to true. If this is set to false it is expected that url for the service has already been reserved using the ActivateUrl.ps1 script or by using netsh with the http add urlacl options.
1. UrlUser - The user or group the exposed URL belongs to. Defaults to Everyone. Used in conjunction with AutoCreateUrlReservations.
1. AutoLog - true or false. Indicates whether or not the service should write sny exceptions to the system event log. If false the service will log exceptions to file instead. Defaults to true.
1. AuthenticateUser - true or false. Indicates whether or not HTTP requests are to be authenticated. Defaults to false.
1. Username - The name of the user one must log in as to interact with the service. Defaults to admin.
1. Password - The password associated with Username. Must be provided when logging on in order to interact with the service. Defaults to password.

###Reserving a URL
If AutoCreateUrlReservations is set to false the URL the service will use needs to be manually reserved. This can be done by using the ActivateUrl.ps1 powershell script or by using netsh http add urlacl.

####ActivateUrl.ps1
This script simplifies URL reservation by reducing what you need to type to get it done for this service. The script will run netsh http add urlacl for you. The script takes the following arguments:

1. url -required The url you wish to reserve for the service.
1. user -optional The user or group the exposed URL belongs to, defaults to Everyone.

####netsh http add urlacl
If you want to handle things yourself you will need to run the following:
netsh http add urlacl url={url} user={user}

###HTTPS
If HttpProtocol is set to https it is expected that a certificate will be have been registered for the service. This must be done manually as the service cannot handle it automatically. This can be done by using the ActivateHttps.ps1 powershell script or by using netsh http add sslcert.

####ActivateHttps.ps1
This script simplifies certificate registration by reducing what you need to type to get it done for this service. The script will run netsh http add sslcert for you. The script takes the following arguments:

1. ipport -required The IP address and port number you wish to register the certificate to.
1. certhash -required The certificate hash with spaces removed.
1. appid -required The id to use for the app. Can be any random Guid but it must be wrapped in braces.
