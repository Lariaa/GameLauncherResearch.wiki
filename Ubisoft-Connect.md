# domains & applications used:
## upc.exe
- public-ws-ubiservices.ubi.com
- channel-service.upc.ubi.com
- public-ws-ubiservices.ubi.com
- dmx.upc.ubisoft.com


All connections are TLS encrypted.

## Analysis

**First attempt:**
Using Proxifier to redirect all connections to a MitM-Proxy with the custom certificate in the local machines trust store fails
Neither Burp Community Edition, Charles Proxy worked.

**Possible reason:**
https://github.com/mitmproxy/mitmproxy/issues/3140
Microsoft Schannel requires proper revocation checks by default and the tools used don't provide CRL and neither OCSP.

**Second attempt:**
Using wiresharks TLS Decryption feature (https://www.comparitech.com/net-admin/decrypt-ssl-with-wireshark/)
The necessary secrets for the "SSLKEYLOGFILE" were dumped with https://github.com/ngo/win-frida-scripts

We are missing the nice treestyle view and search abilities that Charles Proxy or burp provide, but we can filter Wireshark to http traffic and get the http-stream with request and reply in a colored red&blue text view. This is sufficient for now.

## Samples from the wire:

```
POST /v3/profiles/me/events HTTP/1.1
Host: public-ubiservices.ubi.com
User-Agent: Massgate
Cache-Control: private, no-cache, no-transform
Pragma: no-cache, no-transform
Ubi-AppId: f68a4bb5-608a-4ff2-8123-be8ef797e0a6
Authorization: Ubi_v1 t=
Ubi-SessionId: e125bb36-d1d7-462a-b12b-a5cb39202242
Content-Type: application/json
Content-Length: 1803
```

```{
    "events": [{
        "type": "custom.UINav",
        "seqId": 28,
        "createdDate": "2022-01-28T09:14:52.000Z",
        "contexts": [],
        "typeData": {},
        "obj": {
            "buildNumber": 10647,
            "clientVersion": "129.0",
            "ownedGames": 14,
            "id": "p.mainview",
            "index": "news",
            "timeOnFocus": 10,
            "timeOnBlur": 810,
            "generatedFromCache": false,
            "shopVisible": true,
            "userType": "NORMAL",
            "mAccount": false
        }
    }, {
        "type": "custom.UINav",
        "seqId": 29,
        "createdDate": "2022-01-28T09:14:53.000Z",
        "contexts": [],
        "typeData": {},
        "obj": {
            "buildNumber": 10647,
            "clientVersion": "129.0",
            "ownedGames": 14,
            "id": "p.mainview",
            "index": "games",
            "timeOnFocus": 810,
            "timeOnBlur": 811,
            "generatedFromCache": false,
            "shopVisible": true,
            "userType": "NORMAL",
            "mAccount": false
        }
    }, {
        "type": "custom.UINav",
        "seqId": 30,
        "createdDate": "2022-01-28T09:15:00.000Z",
        "contexts": [],
        "typeData": {},
        "obj": {
            "buildNumber": 10647,
            "clientVersion": "129.0",
            "ownedGames": 14,
            "id": "p.mainview",
            "index": "shop",
            "timeOnFocus": 811,
            "timeOnBlur": 817,
            "generatedFromCache": false,
            "shopVisible": true,
            "userType": "NORMAL",
            "mAccount": false
        }
    }, {
        "type": "custom.UINav",
        "seqId": 31,
        "createdDate": "2022-01-28T09:15:00.000Z",
        "contexts": [],
        "typeData": {},
        "obj": {
            "buildNumber": 10647,
            "clientVersion": "129.0",
            "ownedGames": 14,
            "id": "uplayMenu",
            "index": "activateKey",
            "timeOnFocus": 0,
            "timeOnBlur": 0,
            "generatedFromCache": false,
            "shopVisible": true,
            "userType": "NORMAL",
            "mAccount": false
        }
    }, {
        "type": "custom.FollowLink",
        "seqId": 32,
        "createdDate": "2022-01-28T09:15:00.000Z",
        "contexts": [],
        "typeData": {},
        "obj": {
            "buildNumber": 10647,
            "clientVersion": "129.0",
            "ownedGames": 14,
            "sender": "SHOP",
            "linkUrl": "https:\/\/store.ubi.com\/upc\/",
            "target": "UI",
            "metaTag": "",
            "visualAsset": "",
            "linkResult": "200",
            "userType": "NORMAL",
            "mAccount": false
        }
    }],
    "spaceId": "",
    "gameSessionId": "",
    "playerSessionId": ""
}
```

Activating Invalid Keys:

```
POST /v3/profiles/me/events HTTP/1.1
Host: public-ubiservices.ubi.com
User-Agent: Massgate
Cache-Control: private, no-cache, no-transform
Pragma: no-cache, no-transform
Ubi-AppId: f68a4bb5-608a-4ff2-8123-be8ef797e0a6
Authorization: Ubi_v1 t=
Ubi-SessionId: 
Content-Type: application/json
Content-Length: 647
{
    "events": [{
        "type": "custom.ActivateProduct",
        "seqId": 33,
        "createdDate": "2022-01-28T09:15:25.000Z",
        "contexts": [],
        "typeData": {},
        "obj": {
            "buildNumber": 10647,
            "clientVersion": "129.0",
            "ownedGames": 14,
            "packageId": 0,
            "gameId": 0,
            "brandId": 0,
            "failReason": "KEYNOTFOUND",
            "nbKeyAttempts": 3,
            "banned": false,
            "activationTime": 25503,
            "initiatedFrom": "UPLAYMENU",
            "currentGroup": "NORMAL",
            "previousGroup": "NORMAL",
            "nbNormalGames": 14,
            "nbSteamGames": 0,
            "productType": "PAYED",
            "userType": "NORMAL",
            "mAccount": false
        }
    }],
    "spaceId": "",
    "gameSessionId": "",
    "playerSessionId": ""
}
```

## Ubi Download

Ubi Connect constructs the download url and then sends it to dmx.upc.ubisoft.com to get a proper signature for the hmac parameter
This is done in some sort of grpc dialect. To make it more readable you have to use 
https://github.com/claabs/ubisoft-dmx-decode .








## Ressources
* https://github.com/ngo/win-frida-scripts
* https://github.com/claabs/uplay-install-reverse
* https://github.com/claabs/ubisoft-dmx-decode
* https://github.com/lutris/lutris/tree/master/lutris/util/ubisoft
* https://github.com/FriendsOfGalaxy/galaxy-integration-uplay