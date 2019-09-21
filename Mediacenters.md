## Mediacenters overview

The final element of the flemzerd download chain is the media center. Once a media is downloadeda and moved to the library path, media center library needs to be refreshed. Flemzerd allows to define a mediacenter to perform this kind of refresh.

## Available Mediacenters

### Kodi
 Use a Kodi instance as media center.

#### How to use
* Enable `kodi` MediaCenter in configuration file
```
[mediacenters]
    [mediacenters.kodi]
        address = "address"
        port = 9090
```
The port for RPC calls that Kodi uses to allow remote control in not presented in the interface. The default port is 9090 (but can be changed in Kodi configuration files).
