[Wireshark](www.wireshark.org) - Records Traffic and supplied with the proper keymaterial will decrypt TLS connections

[Proxifier](https://www.proxifier.com/) - Not every Application wants to use the system proxy settings. This tool will redirect selected connections to your proxy regardless

Proxy-Software with mitm capabilities for TLS:

* [CharlesProxy](https://www.charlesproxy.com/)
* [Burp Suite](https://portswigger.net/burp)
* [mitmproxy](https://mitmproxy.org/)
* [Fiddler](https://www.telerik.com/fiddler)

[LSASS-Scripts-Frida](https://github.com/ngo/win-frida-scripts) - dumps tls secrets from applications using microsoft schannel for their connections. These can be used in wireshark to decrypt the packets.
