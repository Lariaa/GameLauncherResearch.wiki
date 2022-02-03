# Authentication stuff


## Token Refresh

```
POST < https: //api.amazon.com/auth/token HTTP/1.1>
    Host: api.amazon.com
Accept: application / json
Accept - Language: de_DE
User - Agent: AGSLauncher / 1.0 .0
Content - Type: application / json;
charset = utf - 8
Content - Length: 527

{
    "source_token": "Atnr|XXXXXXXXXXXXX",
    "source_token_type": "refresh_token",
    "requested_token_type": "access_token",
    "app_name": "AGSLauncher for Windows",
    "app_version": "1.0.0"
}
```

```
HTTP / 1.1 200 OK
Server: Server
Date: Thu, 03 Feb 2022 12: 35: 05 GMT
Content - Type: application / json;
charset = UTF - 8
Content - Length: 455
Connection: keep - alive
x - amz - rid: F6YKE7M9YDVZCB8T0FZX
x - amzn - RequestId: 0138 a1d7 - 1e8 b - 499 e - b15a - a03311f0c7eb
X - Amz - Date: Thu, 03 Feb 2022 12: 35: 05 GMT
Cache - Control: no - cache, no - store, must - revalidate
Pragma: no - cache
Vary: Content - Type, Accept - Encoding, X - Amzn - CDN - Cache, X - Amzn - AX - Treatment, User - Agent
Permissions - Policy: interest - cohort = ()

{
    "access_token": "Atna|XXXXX",
    "token_type": "bearer",
    "expires_in": 3600
}

```

## Profile Data

```
GET https://api.amazon.com/user/profile HTTP/1.1
Host: api.amazon.com
Accept: application/json
Accept-Language: de_DE
User-Agent: AGSLauncher/1.0.0
Authorization: bearer Atna|XXXX
```

```
HTTP/1.1 200 OK
Server: Server
Date: Thu, 03 Feb 2022 12:35:06 GMT
Content-Type: application/json;charset=UTF-8
Content-Length: 286
Connection: keep-alive
x-amz-rid: 7YGY5WN0YH3J62ZXYQN5
x-amzn-RequestId: 7a868d3e-d671-4da9-bacc-b4c81600d288
X-Amz-Date: Thu, 03 Feb 2022 12:35:06 GMT
Content-Language: en-US
Vary: Content-Type,Accept-Encoding,X-Amzn-CDN-Cache,X-Amzn-AX-Treatment,User-Agent
Permissions-Policy: interest-cohort=()

{
    "user_id": "amzn1.account.YYYYYYYYYY",
    "name": "John Doe",
    "shipping_address": {
        "country": "Germany",
        "country_code": "DE",
        "street_address": "Sample Street 123",
        "locality": "SampleTown",
        "postal_code": "12345",
        "region": "SampleCountry"
    },
    "postal_code": "654321",
    "email": "me@example.org"
}
```











