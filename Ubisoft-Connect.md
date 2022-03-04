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
GET /v1/applications/f68a4bb5-608a-4ff2-8123-be8ef797e0a6/configuration HTTP/1.1
Host: public-ubiservices.ubi.com
```

```
{
    "configuration": {
        "custom": {
            "resources": [],
            "featuresSwitches": []
        },
        "featuresSwitches": [{
            "name": "ApplicationUsed",
            "value": true
        }, {
            "name": "ClaimKeystorage",
            "value": true
        }, {
            "name": "ClubChallenges",
            "value": true
        }, {
            "name": "ContentFiltering",
            "value": true
        }, {
            "name": "Entities",
            "value": true
        }, {
            "name": "Event",
            "value": true
        }, {
            "name": "Everything",
            "value": true
        }, {
            "name": "ExtendSession",
            "value": true
        }, {
            "name": "FriendsProfiles",
            "value": true
        }, {
            "name": "FriendsProposal",
            "value": true
        }, {
            "name": "FriendsRequest",
            "value": true
        }, {
            "name": "FriendsSuggestions",
            "value": true
        }, {
            "name": "GameAutoPatching",
            "value": true
        }, {
            "name": "GameServiceStatus",
            "value": true
        }, {
            "name": "Gear",
            "value": true
        }, {
            "name": "Localization",
            "value": true
        }, {
            "name": "Merchandise",
            "value": true
        }, {
            "name": "Messaging",
            "value": false
        }, {
            "name": "News",
            "value": true
        }, {
            "name": "PlayerStats",
            "value": true
        }, {
            "name": "Populations",
            "value": true
        }, {
            "name": "Presence",
            "value": false
        }, {
            "name": "Profiles",
            "value": true
        }, {
            "name": "RichPresence",
            "value": true
        }, {
            "name": "SendPopulationsInPlayerStart",
            "value": true
        }, {
            "name": "SocialfeedRead",
            "value": false
        }, {
            "name": "SocialfeedWrite",
            "value": false
        }, {
            "name": "UplayFriends",
            "value": true
        }, {
            "name": "UplayPassport",
            "value": true
        }, {
            "name": "UplayWin",
            "value": true
        }, {
            "name": "Upsell",
            "value": true
        }, {
            "name": "UserProfile",
            "value": true
        }, {
            "name": "Users",
            "value": true
        }, {
            "name": "OverlayBrowser",
            "value": true
        }, {
            "name": "Withdrawal",
            "value": true
        }, {
            "name": "WindowsTestSigningTracking",
            "value": true
        }, {
            "name": "PromoTabOnboardingBubble",
            "value": false
        }, {
            "name": "DownloadServiceUrlSigning",
            "value": true
        }, {
            "name": "AdSpotlight",
            "value": true
        }, {
            "name": "Recommendations",
            "value": true
        }, {
            "name": "Wallet",
            "value": true
        }, {
            "name": "CnTunnel",
            "value": true
        }, {
            "name": "WalletRewards",
            "value": true
        }, {
            "name": "PNOTChannel",
            "value": true
        }, {
            "name": "WithdrawalRightsFromLegal",
            "value": false
        }],
        "gatewayResources": [{
            "url": "https://{env}public-ubiservices.ubi.com/{version}/profiles/connections",
            "name": "all_connections",
            "version": 1
        }, {
            "url": "https://{env}public-ubiservices.ubi.com/{version}/profiles/entities",
            "name": "all_profiles/entities",
            "version": 2
        }, {
            "url": "https://{env}public-ubiservices.ubi.com/{version}/spaces/entities",
            "name": "all_spaces/entities",
            "version": 2
        }, {
            "url": "https://{env}public-ubiservices.ubi.com/{version}/certificates",
            "name": "certificates",
            "version": 1
        }, {
            "url": "https://{env}public-ubiservices.ubi.com/{version}/spaces/{spaceId}/configs/events",
            "name": "configs/events",
            "version": 1
        }, {
            "url": "https://{env}public-ubiservices.ubi.com/{version}/profiles/{profileId}/connections",
            "name": "connections",
            "version": 1
        }, {
            "url": "https://{env}public-ubiservices.ubi.com/{version}/profiles/{profileId}/events",
            "name": "events",
            "version": 1
        }, {
            "url": "https://{env}public-ubiservices.ubi.com/{version}/profiles/me/friends",
            "name": "friends",
            "version": 1
        }, {
            "url": "https://{env}public-ubiservices.ubi.com/{version}/profiles/me/news",
            "name": "news",
            "version": 1
        }, {
            "url": "https://{env}public-ubiservices.ubi.com/{version}/profiles/me/populations",
            "name": "populations",
            "version": 1
        }, {
            "url": "https://{env}public-ubiservices.ubi.com/{version}/profiles",
            "name": "profiles",
            "version": 1
        }, {
            "url": "https://{env}public-ubiservices.ubi.com/{version}/profiles/{profileId}/club/actions",
            "name": "profiles/actions",
            "version": 1
        }, {
            "url": "https://{env}public-ubiservices.ubi.com/{version}/profiles/me/applications",
            "name": "profiles/applications",
            "version": 1
        }, {
            "url": "https://{env}public-ubiservices.ubi.com/{version}/profiles/{profileId}/entities",
            "name": "profiles/entities",
            "version": 1
        }, {
            "url": "https://{env}public-ubiservices.ubi.com/{version}/profiles/{profileId}/club/rewards",
            "name": "profiles/rewards",
            "version": 2
        }, {
            "url": "https://{env}public-ubiservices.ubi.com/{version}/spaces/{spaceId}/actions",
            "name": "spaces/actions",
            "version": 1
        }, {
            "url": "https://{env}public-ubiservices.ubi.com/{version}/spaces/{spaceId}/club",
            "name": "spaces/club",
            "version": 1
        }, {
            "url": "https://{env}public-ubiservices.ubi.com/{version}/spaces/{spaceId}/entities",
            "name": "spaces/entities",
            "version": 1
        }, {
            "url": "https://{env}public-ubiservices.ubi.com/{version}/spaces/news",
            "name": "spaces/news",
            "version": 1
        }, {
            "url": "https://{env}public-ubiservices.ubi.com/{version}/spaces/{spaceId}/rewards",
            "name": "spaces/rewards",
            "version": 1
        }, {
            "url": "https://{env}public-ubiservices.ubi.com/{version}/users",
            "name": "users/create",
            "version": 2
        }, {
            "url": "https://{env}public-ubiservices.ubi.com/{version}/users/validatecreation",
            "name": "users/validatecreation",
            "version": 2
        }, {
            "url": "https://{env}public-ubiservices.ubi.com/{version}/profiles/{profileId}/wall",
            "name": "wall",
            "version": 1
        }, {
            "url": "https://{env}public-ubiservices.ubi.com/{version}/profiles/{profileId}/wall/{postId}/comments",
            "name": "wall/comments",
            "version": 1
        }, {
            "url": "https://{env}public-ubiservices.ubi.com/{version}/profiles/{profileId}/wall/{postId}/likes",
            "name": "wall/likes",
            "version": 1
        }, {
            "url": "wss://{env}public-ws-ubiservices.ubi.com/{version}/websocket",
            "name": "websocket/server",
            "version": 2
        }],
        "storm": {},
        "sdkConfig": {
            "remoteLogs": {
                "ubiservicesLogLevel": "None",
                "prodLogLevel": "None"
            },
            "httpSafetySleepTime": 0,
            "keepAliveTimeoutMin": 10,
            "timeoutSec": 30,
            "httpParam": {
                "timeoutParam": {
                    "initialDelayMsec": 30000
                }
            },
            "websocketParam": {
                "timeoutParam": {
                    "initialDelayMsec": 30000
                }
            }
        },
        "clubServices": [{
            "url": "https://secure.ubi.com/UplayServices/UplayFacade/DownloadServicesRESTXML.svc/REST/XML/?url",
            "name": "DownloadServiceUrl"
        }, {
            "url": "http://static8.ubi.com/u/Uplay/",
            "name": "DynContentBaseUrl"
        }, {
            "url": "http://static8.ubi.com/private/{env}/",
            "name": "DynContentSecureBaseUrl"
        }, {
            "url": "http://static8.ubi.com/private/{env}/u/Uplay/Packages/linkapp/1.1/",
            "name": "LinkappBaseUrl"
        }, {
            "url": "http://static8.ubi.com/private/{env}/u/Uplay/",
            "name": "MovieBaseUrl"
        }, {
            "url": "http://static8.ubi.com/private/{env}/u/Uplay/Packages/1.5-Share-rc/",
            "name": "PackageBaseUrl"
        }, {
            "url": "https://{env}uplay.ubi.com/UplayServices/UplayFacade/ProfileServicesFacadeRESTXML.svc/REST/",
            "name": "WebServiceBaseUrl"
        }],
        "platformConfig": {
            "uplayGameCode": "AVA",
            "applicationId": "f68a4bb5-608a-4ff2-8123-be8ef797e0a6",
            "spaceId": "e17be87d-2996-4f3b-97c4-19bb2dae2933",
            "platform": "PC",
            "environment": "prod"
        },
        "legacyUrls": [{
            "url": "https://{env}friendsservice.ubi.com/friendsservice.svc/REST/",
            "name": "friends"
        }, {
            "url": "https://{env}signupservice.ubi.com/PublicSignupService.svc/REST/",
            "name": "signup"
        }, {
            "url": "https://{env}wspuplay-ext.ubi.com/UplayServices/ShareServices/GameClientServices.svc/REST/JSON/",
            "name": "uplayShare"
        }, {
            "url": "https://{env}wspuplay-ext.ubi.com/UplayServices/TvServices/ClientServices.svc/REST/JSON/",
            "name": "uplayTv"
        }, {
            "url": "https://{env}wspuplay-ext.ubi.com/UplayServices/WinServices/GameClientServices.svc/REST/JSON/",
            "name": "uplayWin"
        }, {
            "url": "http://{env}wspuplay.ubi.com/UplayServices/ShareServices/ClientServices.svc/REST/JSON/",
            "name": "uplayWinPlural"
        }],
        "events": {
            "queues": [{
                "name": "A",
                "sendPeriodMilliseconds": 30000
            }, {
                "name": "B",
                "sendPeriodMilliseconds": 30000
            }, {
                "name": "C",
                "sendPeriodMilliseconds": 30000
            }],
            "tags": []
        },
        "resources": [{
            "name": "profiles",
            "value": null
        }, {
            "name": "profiles/entities",
            "value": null
        }, {
            "name": "profiles2",
            "value": null
        }, {
            "name": "spaces/entities",
            "value": null
        }],
        "uplayServices": [{
            "url": "https://secure.ubi.com/UplayServices/UplayFacade/DownloadServicesRESTXML.svc/REST/XML/?url",
            "name": "DownloadServiceUrl"
        }, {
            "url": "http://static8.ubi.com/u/Uplay/",
            "name": "DynContentBaseUrl"
        }, {
            "url": "http://static8.ubi.com/private/{env}/",
            "name": "DynContentSecureBaseUrl"
        }, {
            "url": "http://static8.ubi.com/private/{env}/u/Uplay/Packages/linkapp/1.1/",
            "name": "LinkappBaseUrl"
        }, {
            "url": "http://static8.ubi.com/private/{env}/u/Uplay/",
            "name": "MovieBaseUrl"
        }, {
            "url": "http://static8.ubi.com/private/{env}/u/Uplay/Packages/1.5-Share-rc/",
            "name": "PackageBaseUrl"
        }, {
            "url": "https://{env}uplay.ubi.com/UplayServices/UplayFacade/ProfileServicesFacadeRESTXML.svc/REST/",
            "name": "WebServiceBaseUrl"
        }]
    }
}
```

```
public-ubiservices.ubi.com/v1/users/onlineStatuses?UserIds=USERID
```

```

{
    "onlineStatuses": [{
        "connections": [{
            "applicationId": "f68a4bb5-608a-4ff2-8123-be8ef797e0a6",
            "connectionProfileId": "USERID",
            "createdAt": "2022-03-04T18:24:07.3283336Z",
            "lastModifiedAt": "2022-03-04T18:24:07.3283336Z",
            "stagingSpaceId": ""
        }],
        "manuallySet": true,
        "onlineStatus": "offline",
        "userId": "USERID"
    }]
}
```

```public-ubiservices.ubi.com/v1/profiles/USERID/global/ubiconnect/economy/api/units```
```
{"profileId":"USERID","units":47}
```

```
public-ubiservices.ubi.com/v2/profiles/me/2fa
```
```
{"active":false,"codeGenerationPreference":[]}
```

```
GET public-ubiservices.ubi.com/v3/users/me
```

```
{
    "userId": "USERID",
    "username": "USERNAME",
    "nameOnPlatform": "USERNAME",
    "accountIssues": null,
    "communicationOptIn": false,
    "communicationThirdPartyOptIn": false,
    "country": "DE",
    "dateCreated": "2036-02-08T12:14:37.9900000Z",
    "dateAnonymized": null,
    "dateOfBirth": "1800-01-01T00:00:00.0000000Z",
    "email": "MAILADRESS",
    "firstName": null,
    "gender": null,
    "hasAcceptedLegalOptins": true,
    "lastName": null,
    "preferredLanguage": "de",
    "status": {
        "autoGeneratedUsername": false,
        "dateOfBirthApproximated": false,
        "invalidEmail": false,
        "missingRequiredInformation": false,
        "pendingDeactivation": false,
        "targetDeactivationDate": null,
        "recoveringPassword": false,
        "passwordUpdateRequired": false,
        "reserved": false,
        "changeEmailPending": false,
        "inactiveAccount": false,
        "generalStatus": "activated",
        "suspiciousActivity": false,
        "locked": false,
        "minor": false,
        "testAccount": false,
        "phoneActivated": false
    },
    "phone": null,
    "accountType": "Ubisoft"
}
```


```
GET public-ubiservices.ubi.com/v3/users/me/profiles
```

```
{
    "profiles": [{
        "profileId": "PROFILEID",
        "userId": "USERID",
        "platformType": "epic",
        "idOnPlatform": "idOnPlatform",
        "nameOnPlatform": "nameOnPlatform"
    }, {
        "profileId": "PROFILEID",
        "userId": "USERID",
        "platformType": "uplay",
        "idOnPlatform": "idOnPlatform",
        "nameOnPlatform": "nameOnPlatform"
    }]
}
```

```
GET public-ubiservices.ubi.com/v1/profiles/USERID/global/ubiconnect/economy/api/metaprogression
```

```
{"profileId":"USERID","level":<Level>,"xp":<experience>}
```


```
POST public-ubiservices.ubi.com/v3/profiles/me/events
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