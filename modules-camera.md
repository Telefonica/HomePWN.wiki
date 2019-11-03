This section is intended for modules that have to do with cameras. It can focus on exploiting and/or searching for vulnerabilities, connecting to remote cameras, etc. To load a module from this category *load camera/module*.

|   **Required**    | **Total modules**   |
|  :-------------:  | :-----------------: | 
|        --         |         2           |

The modules are listed below with their description and options to configure.

## cve-2018-5726

This module allows you to get information ftom a Marter IP CAM bypassing authentication exploiting the vulnerability with CVE-2018-5726.

| Option        |    Required   |  Description   |
| :-----------: | :-----------: |  ------------- |
| rhost  |True  |  Remote host IP|

## video-capture 

With this module it's possible to capture video from an IP camera.

| Option        |    Required   |  Description   |
| :-----------: | :-----------: |  ------------- |
| uri  |True  |   URI target to capture video (example: rtsp://ip:port)   |
