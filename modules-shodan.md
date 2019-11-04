Modules related to Shodan searches will be stored in this category. You can search for IP cameras, Samsung TVs, Philips bulbs, etc. To load a module from this category *load shodan/module*.

|   **Required**    | **Total modules**   |
|  :-------------:  | :-----------------: | 
|   Shodan API Key  |         5           |

The modules are listed below with their description and options to configure.

## check-host

With this module you will be able to check the information that Shodan has of a certain host.

| Option        |    Required   |  Description   |
| :-----------: | :-----------: |  ------------- |
| apishodan |True |    Shodan API KEY  | 
| rhost  | True  | Host to check the information in Shodan |

## ip-camera

Launch this module with your Shodan API Key to get IP addresses for cams. Possible searches:

* Abelcam: abelcam
* Netwave: Server: Netwave IP Camera
* Webcamxp: webcamxp
* Vivotek: Vivotek Network Camera
* Blue Iris: http.favicon.hash:-520888198
* Netatmo: lighttpd 1.4.35 404 port:"80" 345

| Option        |    Required   |  Description   |
| :-----------: | :-----------: |  ------------- |
| apishodan |True |    Shodan API KEY  | 
| file  | True  | File to dump or read the data |
| search  | True  | Camera to search |

## mqtt

Launch this module with your Shodan API Key to get IP addresses with accessible MQTT protocol.

| Option        |    Required   |  Description   |
| :-----------: | :-----------: |  ------------- |
| apishodan |True |    Shodan API KEY  | 
| file  | True  | File to dump or read the data |

## philipshue

Launch this module to find philips hue lights in Shodan.

| Option        |    Required   |  Description   |
| :-----------: | :-----------: |  ------------- |
| apishodan |True |    Shodan API KEY  | 
| file  | True  | File to dump or read the data |

## samsung-tv

Launch this module with your Shodan API Key to find Samsun smart TV. Search term: product:samsung http.

| Option        |    Required   |  Description   |
| :-----------: | :-----------: |  ------------- |
| apishodan |True |    Shodan API KEY  | 
| file  | True  | File to dump or read the data |