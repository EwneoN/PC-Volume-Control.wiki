# PC-Volume-Control
A small web service for controlling of the volume and default playback device of the hosting machine. Users are able to interact with the service via a Nancy Module which exposes a single page application with controls for setting the volume and default playback device. A JSON API is also exposed via the Nancy Module which exposes methods that allows other applications to interact with the service.

##Installation
As this application is a Windows service it will need to be installed in order to run. At this stage no installer project exists for this application so we will need to create the service manually. This can be done by using the sc command line program or by using the included Install.ps1 powershell script.

###Installation.ps1
This powershell script will run sc create for you. In order for the script to run you will need to provided the following arguments:
1. serviceName (optional). The name you wish to give the service. If this is not provided it will default to PC Volume Contoller.
1. displayName (optional). The short name you wish to give the service. If this is not provided it will default to PC Volume Contoller.
1. user (optional). The domain user you want the service to run under. If this is not provided it will default to Local System user.
1. password (optional). The password for the provided user.

