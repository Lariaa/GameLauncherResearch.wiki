# eu.patch.battle.net

```
GET /bna/versions?nocache=986933560 HTTP/1.1
Host: eu.patch.battle.net:1119
User-Agent: agent/2.25.5.7614
```

```
HTTP/1.1 200 OK
Server: Protocol HTTP
Content-Length: 990
Connection: close
Content-Type: application/octet-stream

Region!STRING:0|BuildConfig!HEX:16|CDNConfig!HEX:16|KeyRing!HEX:16|BuildId!DEC:4|VersionsName!String:0|ProductConfig!HEX:16
## seqn = 883010
us|299b47ec3654e14aebcbb030e499fb2e|9b90e599e895896a7577893f24e6fc53||13279|2.9.0.13279|cb43342ae016258bbbbc2300d0995f73
eu|299b47ec3654e14aebcbb030e499fb2e|9b90e599e895896a7577893f24e6fc53||13279|2.9.0.13279|cb43342ae016258bbbbc2300d0995f73
cn|299b47ec3654e14aebcbb030e499fb2e|9b90e599e895896a7577893f24e6fc53||13279|2.9.0.13279|cb43342ae016258bbbbc2300d0995f73
kr|299b47ec3654e14aebcbb030e499fb2e|9b90e599e895896a7577893f24e6fc53||13279|2.9.0.13279|cb43342ae016258bbbbc2300d0995f73
tw|299b47ec3654e14aebcbb030e499fb2e|9b90e599e895896a7577893f24e6fc53||13279|2.9.0.13279|cb43342ae016258bbbbc2300d0995f73
sg|299b47ec3654e14aebcbb030e499fb2e|9b90e599e895896a7577893f24e6fc53||13279|2.9.0.13279|cb43342ae016258bbbbc2300d0995f73
beta|29589cc0d24e38dbdbc80014e586d509|9b90e599e895896a7577893f24e6fc53||13280|2.9.0.13280|cb43342ae016258bbbbc2300d0995f73
```

```
GET /bna/cdns?nocache=2309768068 HTTP/1.1
Host: eu.patch.battle.net:1119
User-Agent: agent/2.25.5.7614
```


```
HTTP/1.1 200 OK
Server: Protocol HTTP
Content-Length: 1921
Connection: close
Content-Type: application/octet-stream

Name!STRING:0|Path!STRING:0|Hosts!STRING:0|Servers!STRING:0|ConfigPath!STRING:0
## seqn = 334274
eu|tpr/bnt002|level3.blizzard.com eu.cdn.blizzard.com|http://eu.cdn.blizzard.com/?maxhosts=4 http://level3.blizzard.com/?maxhosts=4 https://blzddist1-a.akamaihd.net/?fallback=1&maxhosts=4 https://eu.cdn.blizzard.com/?fallback=1&maxhosts=4 https://level3.ssl.blizzard.com/?fallback=1&maxhosts=4|tpr/configs/data
kr|tpr/bnt002|level3.blizzard.com kr.cdn.blizzard.com blizzard.gcdn.cloudn.co.kr|http://blizzard.gcdn.cloudn.co.kr/?maxhosts=4 http://kr.cdn.blizzard.com/?maxhosts=4 http://level3.blizzard.com/?maxhosts=4 https://blizzard.gcdn.cloudn.co.kr/?fallback=1&maxhosts=4 https://blzddist1-a.akamaihd.net/?fallback=1&maxhosts=4 https://blzddistkr1-a.akamaihd.net/?fallback=1&maxhosts=4 https://kr.cdn.blizzard.com/?fallback=1&maxhosts=4 https://level3.ssl.blizzard.com/?fallback=1&maxhosts=4|tpr/configs/data
cn|tpr/bnt002|client02.pdl.wow.battlenet.com.cn client05.pdl.wow.battlenet.com.cn|http://client02.pdl.wow.battlenet.com.cn/?maxhosts=4 http://client05.pdl.wow.battlenet.com.cn/?maxhosts=4 https://blzddist1-a.akamaihd.net/?fallback=1&maxhosts=4 https://client02.pdl.wow.battlenet.com.cn/?fallback=1&maxhosts=4 https://client05.pdl.wow.battlenet.com.cn/?fallback=1&maxhosts=4|tpr/configs/data
us|tpr/bnt002|level3.blizzard.com us.cdn.blizzard.com|http://level3.blizzard.com/?maxhosts=4 http://us.cdn.blizzard.com/?maxhosts=4 https://blzddist1-a.akamaihd.net/?fallback=1&maxhosts=4 https://level3.ssl.blizzard.com/?fallback=1&maxhosts=4 https://us.cdn.blizzard.com/?fallback=1&maxhosts=4|tpr/configs/data
tw|tpr/bnt002|level3.blizzard.com us.cdn.blizzard.com|http://level3.blizzard.com/?maxhosts=4 http://us.cdn.blizzard.com/?maxhosts=4 https://blzddist1-a.akamaihd.net/?fallback=1&maxhosts=4 https://level3.ssl.blizzard.com/?fallback=1&maxhosts=4 https://us.cdn.blizzard.com/?fallback=1&maxhosts=4|tpr/configs/data
```


```
GET /agent HTTP/1.1
Host: eu.patch.battle.net:1119
User-Agent: agent/2.25.5.7614
Accept: */*
Connection: close
```

```
HTTP/1.1 404 Not Found
Server: Protocol HTTP
Connection: close
```

```
GET /agent/cdns?nocache=3265711836 HTTP/1.1
Host: eu.patch.battle.net:1119
User-Agent: agent/2.25.5.7614
```
```
HTTP/1.1 200 OK
Server: Protocol HTTP
Content-Length: 1921
Connection: close
Content-Type: application/octet-stream

Name!STRING:0|Path!STRING:0|Hosts!STRING:0|Servers!STRING:0|ConfigPath!STRING:0
## seqn = 334210
eu|tpr/bnt001|level3.blizzard.com eu.cdn.blizzard.com|http://eu.cdn.blizzard.com/?maxhosts=4 http://level3.blizzard.com/?maxhosts=4 https://blzddist1-a.akamaihd.net/?fallback=1&maxhosts=4 https://eu.cdn.blizzard.com/?fallback=1&maxhosts=4 https://level3.ssl.blizzard.com/?fallback=1&maxhosts=4|tpr/configs/data
kr|tpr/bnt001|level3.blizzard.com kr.cdn.blizzard.com blizzard.gcdn.cloudn.co.kr|http://blizzard.gcdn.cloudn.co.kr/?maxhosts=4 http://kr.cdn.blizzard.com/?maxhosts=4 http://level3.blizzard.com/?maxhosts=4 https://blizzard.gcdn.cloudn.co.kr/?fallback=1&maxhosts=4 https://blzddist1-a.akamaihd.net/?fallback=1&maxhosts=4 https://blzddistkr1-a.akamaihd.net/?fallback=1&maxhosts=4 https://kr.cdn.blizzard.com/?fallback=1&maxhosts=4 https://level3.ssl.blizzard.com/?fallback=1&maxhosts=4|tpr/configs/data
cn|tpr/bnt001|client02.pdl.wow.battlenet.com.cn client05.pdl.wow.battlenet.com.cn|http://client02.pdl.wow.battlenet.com.cn/?maxhosts=4 http://client05.pdl.wow.battlenet.com.cn/?maxhosts=4 https://blzddist1-a.akamaihd.net/?fallback=1&maxhosts=4 https://client02.pdl.wow.battlenet.com.cn/?fallback=1&maxhosts=4 https://client05.pdl.wow.battlenet.com.cn/?fallback=1&maxhosts=4|tpr/configs/data
us|tpr/bnt001|level3.blizzard.com us.cdn.blizzard.com|http://level3.blizzard.com/?maxhosts=4 http://us.cdn.blizzard.com/?maxhosts=4 https://blzddist1-a.akamaihd.net/?fallback=1&maxhosts=4 https://level3.ssl.blizzard.com/?fallback=1&maxhosts=4 https://us.cdn.blizzard.com/?fallback=1&maxhosts=4|tpr/configs/data
tw|tpr/bnt001|level3.blizzard.com us.cdn.blizzard.com|http://level3.blizzard.com/?maxhosts=4 http://us.cdn.blizzard.com/?maxhosts=4 https://blzddist1-a.akamaihd.net/?fallback=1&maxhosts=4 https://level3.ssl.blizzard.com/?fallback=1&maxhosts=4 https://us.cdn.blizzard.com/?fallback=1&maxhosts=4|tpr/configs/data
```

```
GET /agent/versions?nocache=151640440 HTTP/1.1
Host: eu.patch.battle.net:1119
```

```
HTTP/1.1 200 OK
Server: Protocol HTTP
Content-Length: 741
Connection: close
Content-Type: application/octet-stream

Region!STRING:0|BuildConfig!HEX:16|CDNConfig!HEX:16|KeyRing!HEX:16|BuildId!DEC:4|VersionsName!String:0|ProductConfig!HEX:16
## seqn = 848514
us|abecdd6170f0a6791d0006ce93d558cd|e8b3df602e7d03c59233dcb7035be50c||7614|2.25.5.7614|f63be1c125607f1027a0d61519a16903
eu|abecdd6170f0a6791d0006ce93d558cd|e8b3df602e7d03c59233dcb7035be50c||7614|2.25.5.7614|f63be1c125607f1027a0d61519a16903
cn|abecdd6170f0a6791d0006ce93d558cd|e8b3df602e7d03c59233dcb7035be50c||7614|2.25.5.7614|f63be1c125607f1027a0d61519a16903
kr|abecdd6170f0a6791d0006ce93d558cd|e8b3df602e7d03c59233dcb7035be50c||7614|2.25.5.7614|f63be1c125607f1027a0d61519a16903
tw|abecdd6170f0a6791d0006ce93d558cd|e8b3df602e7d03c59233dcb7035be50c||7614|2.25.5.7614|f63be1c125607f1027a0d61519a16903
```

```GET /catalogs/cdns?nocache=16438040271942286 HTTP/1.1
Host: eu.patch.battle.net:1119
User-Agent: Battle.net/2.9.0.13279 (retail)
```

```
HTTP/1.1 200 OK
Server: Protocol HTTP
Content-Length: 1618
Connection: close
Content-Type: application/octet-stream

Name!STRING:0|Path!STRING:0|Hosts!STRING:0|Servers!STRING:0|ConfigPath!STRING:0
## seqn = 334402
eu|tpr/catalogs|level3.blizzard.com eu.cdn.blizzard.com|http://eu.cdn.blizzard.com/?maxhosts=4 http://level3.blizzard.com/?maxhosts=4 https://blzddist1-a.akamaihd.net/?fallback=1&maxhosts=4 https://eu.cdn.blizzard.com/?fallback=1&maxhosts=4 https://level3.ssl.blizzard.com/?fallback=1&maxhosts=4|tpr/configs/data
kr|tpr/catalogs|level3.blizzard.com kr.cdn.blizzard.com blizzard.gcdn.cloudn.co.kr|http://blizzard.gcdn.cloudn.co.kr/?maxhosts=4 http://kr.cdn.blizzard.com/?maxhosts=4 http://level3.blizzard.com/?maxhosts=4 https://blizzard.gcdn.cloudn.co.kr/?fallback=1&maxhosts=4 https://blzddist1-a.akamaihd.net/?fallback=1&maxhosts=4 https://blzddistkr1-a.akamaihd.net/?fallback=1&maxhosts=4 https://kr.cdn.blizzard.com/?fallback=1&maxhosts=4 https://level3.ssl.blizzard.com/?fallback=1&maxhosts=4|tpr/configs/data
cn|tpr/catalogs|client02.pdl.wow.battlenet.com.cn client05.pdl.wow.battlenet.com.cn|http://client02.pdl.wow.battlenet.com.cn/?maxhosts=4 http://client05.pdl.wow.battlenet.com.cn/?maxhosts=4 https://blzddist1-a.akamaihd.net/?fallback=1&maxhosts=4 https://client02.pdl.wow.battlenet.com.cn/?fallback=1&maxhosts=4 https://client05.pdl.wow.battlenet.com.cn/?fallback=1&maxhosts=4|tpr/configs/data
us|tpr/catalogs|level3.blizzard.com us.cdn.blizzard.com|http://level3.blizzard.com/?maxhosts=4 http://us.cdn.blizzard.com/?maxhosts=4 https://blzddist1-a.akamaihd.net/?fallback=1&maxhosts=4 https://level3.ssl.blizzard.com/?fallback=1&maxhosts=4 https://us.cdn.blizzard.com/?fallback=1&maxhosts=4|tpr/configs/data
```
# nydus.battle.net

```
GET /Bnet/zxx/client/bgs-key-fingerprint HTTP/1.1
Host: nydus.battle.net
```

```
HTTP/1.1 302 Found
Date: Wed, 02 Feb 2022 12:12:41 GMT
Server: Apache
Cache-Control: max-age=900, private
Edge-Control: no-store
Location: http://prod.depot.battle.net/adff75d57de90974f8e383c2a54ebd3d83838899d938fe33369a4e305f224fa9.bpk
Content-Length: 281
Connection: close
Content-Type: text/html; charset=iso-8859-1

<!DOCTYPE HTML PUBLIC "-//IETF//DTD HTML 2.0//EN">
<html><head>
<title>302 Found</title>
</head><body>
<h1>Found</h1>
<p>The document has moved <a href="http://prod.depot.battle.net/adff75d57de90974f8e383c2a54ebd3d83838899d938fe33369a4e305f224fa9.bpk">here</a>.</p>
</body></html>
```
