As you can see in https://github.com/Lariaa/GameLauncherResearch/wiki/Battle.net-Unpinned-Sample-Traces
the client downloads a bpk file which contains hashed public keys for the various hosts.

Therefore regular methods of using a mitm proxy and a custom cert in the windows truststore are bound to fail.