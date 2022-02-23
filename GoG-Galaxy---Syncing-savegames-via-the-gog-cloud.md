Cloudsync for Savegames:

To see if a certain game supports this feature we ask for the ****clientId****. Which can be acquired from `goggame-<GAMEID>.info` file in game directory.

`GET /components/galaxy_client/clients/<CLIENTID>?component_version=2.0.43 HTTP/1.1
Host    remote-config.gog.com`

for DeusEx: Mankind Divided

which gives us back

```
{
    "version": "1.2.37",
    "content": {
        "MacOS": {
            "overlay": {
                "supported": false
            },
            "cloudStorage": {
                "enabled": false,
                "locations": []
            }
        },
        "Windows": {
            "overlay": {
                "supported": true
            },
            "cloudStorage": {
                "enabled": true,
                "locations": [
                    {
                        "name": "saves",
                        "location": "\u003C?DOCUMENTS?\u003E\/My Games\/Deus Ex Mankind Divided\/Saves"
                    }
                ]
            }
        },
        "cloudStorage": {
            "quota": 1048576000
        }
    },
    "bases": []
} 
```
Every file from this savegame folder is uploaded via

```
HTTP/1.1 100 Continue

PUT /v1/>USERID>/>GAMEID>/saves/Quick Save (Backup)(12_28_2021 5-34-49 PM).jpg?_gog_request_id=<REQUESTID> HTTP/1.1
Host: cloudstorage.gog.com
Accept: */*
Accept-Encoding: gzip
X-Session: 7058611697133901917
X-Send-Time: Sat, 29 Jan 2022 12:58:28 GMT
X-Schedule-Time: Sat, 29 Jan 2022 12:58:28 GMT
X-Operation: 61f539f41055dafc
X-Object-Meta-User-Agent: GOGGalaxyCommunicationService/2.0.4.164 (Windows_32bit)
X-Object-Meta-LocalLastModified: 2021-12-28T16:34:50+00:00
User-Agent: GOGGalaxyCommunicationService/2.0.4.164 (Windows_32bit)
Etag: f82b6bc83773cd1587460941b63c03b3
Content-Type: application/octet-stream
Content-Encoding: gzip
Authorization: Bearer 
Content-Length: 32250
Expect: 100-continue
```
Game used for this example is Disco Elysium.


Upload error:

if you fail to add the correct **_gog_request_id** the server will reply with:

```
{
    "error": "forbidden",
    "error_description": "Only owner of the resource can access it"
}
```

TODO: figure out how the _gog_request_id is generated.

The string ```gog_request_id``` can be found in the following files that might serve as a target for decompiling /hooking

```
C:\ProgramData\GOG.com\Galaxy\logs\CommunicationService.log
C:\ProgramData\GOG.com\Galaxy\redists\GalaxyCommunication.exe
C:\ProgramData\GOG.com\Galaxy\redists\peer\msvc-15\GalaxyPeer.dll
C:\ProgramData\GOG.com\Galaxy\redists\peer\msvc-15\GalaxyPeer64.dll)
C:\ProgramData\GOG.com\Galaxy\redists\peer\msvc-16\GalaxyPeer.dll
C:\ProgramData\GOG.com\Galaxy\redists\peer\msvc-16\GalaxyPeer64.dll)
C:\ProgramData\GOG.com\Galaxy\redists\peer\msvc-17\GalaxyPeer.dll)
C:\ProgramData\GOG.com\Galaxy\redists\peer\msvc-17\GalaxyPeer64.dll)
C:\ProgramData\GOG.com\Galaxy\redists\peer\msvc-18\GalaxyPeer.dll)
C:\ProgramData\GOG.com\Galaxy\redists\peer\msvc-18\GalaxyPeer64.dll)
```

