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

### Jellyfin
 Use a Jellyfin instance as media center.

#### How to use
* Enable `jellyfin` MediaCenter in configuration file
```
[mediacenters]
    [mediacenters.jellyfin]
        address = "http://address"
        port = 8096
        apikey = "jellyfin_api_key"
```

The protocol used can be http or https. If not specified, default port is 8096. A valid API must be provided. This Jellyfin API key can be generated in Jellyfin settings.