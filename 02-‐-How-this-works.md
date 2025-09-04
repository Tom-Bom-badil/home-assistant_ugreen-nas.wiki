## 📚 The main components

This integration has two parts:

- A Token Server running as a Docker container. It retrieves and renews tokens.
- A Home-Assistant integration. It uses the token to read data from the NAS and update your sensors.

Both parts are needed. Without the Token Server, the integration cannot retrieve any data, as every readout of the API requires a valid token.

<img src="https://github.com/user-attachments/assets/36c2607a-c148-4df0-94cf-1ed5328c862e" />

## 📝 What? T-o-k-e-n?

A token is a commonly used _digital key_ for accessing a web service. It tells the NAS that you're authorized to access it, so you don’t need to log in from scratch each time. The token is generated after the initial login and typically appears as a long string of letters and numbers.

Most API tokens are only valid for a limited period. Once expired, a new login is required to obtain a fresh token. Based on current observations, tokens on Ugreen NAS devices appear to remain valid for up to one year _(unverified)_.

The Token Server manages the token for you. It simulates a browser-based user interaction with the NAS for retrieving and renewing the token as needed.

Before the integration can poll data, it contacts the Token Server via a dedicated port (default: 4115), passing your username and password. The Token Server logs in to UGOS using these credentials, extracts the token from the NAS response, and returns it to the integration.

## 🚀 Ok, got it. And then?

After the integration has received a valid token from the Token Server, it can read data from the NAS by using a set of dedicated 'commands' (see [here](https://github.com/Tom-Bom-badil/home-assistant_ugreen-nas/wiki/04-%E2%80%90-Device-API)).

Example command:
`GET /ugreen/v1/sysinfo/machine/common?token=ABCDEF1234567890FEDCBA`

The NAS will answer the request with a so-called _JSON_ string of keys and corresponding data (`key1:data,key2:data,...`):
```JSON
{"code":200,"msg":"success","data":{"common":{"nas_name":"NAS","nas_owner":"-","model":"DXP4800 Plus","serial":"deleted","color":"gray","mac":["deleted"],"system_version":"1.5.0.2628","run_time":2763634,"last_turn_on_time":"2025-06-05 20:51:06","last_turn_on_timestamp":1749149466,"repair_start_time":0,"repair_end_time":0},"hardware":{"cpu":[{"model":"Intel(R) Pentium(R) Gold 8505","ghz":4400,"core":5,"thread":6,"temperature":50}],"mem":[{"manufacturer":"Micron Technology","model":"CT32G48C40S5.M16A1","size":34359738368,"mhz":"4800 MHz"},{"manufacturer":"Micron Technology","model":"CT32G48C40S5.M16A1","size":34359738368,"mhz":"4800 MHz"}],"net":[{"model":"bridge0","ip":"192.168.178.9","mac":"deleted","speed":1000,"duplex":"","mtu":1500,"mask":"255.255.255.0"}],"ups":[{"model":"1","vendor":"noname","power_free""}],"usb":[{"model":"WDC WD50NDZW-11BCSS1","vendor":"Western Digital Technologies, Inc.","device_type":0}],"gpu":null}},"time":0.495011955}
```

You can even test this yourself in any browser. Just use the NAS IP, port, request type, and your token (see [here](https://github.com/Tom-Bom-badil/home-assistant_ugreen-nas/blob/main/deprecated/docs/how_to_setup.md#-step-1-get-the-token-easy-way) how to obtain a token manually):
```
http://IP:Port/request_type?token=ABCDEF1234567890FEDCBA
```

For example:
```
http://192.168.178.9:9999/ugreen/v1/sysinfo/machine/common?token=ABCDEF1234567890FEDCBA
```

The integration sends all known 'commands' towards the NAS every 60 seconds (quickly changing sensors like CPU Load or CPU Temp are even read every 5 seconds). After receiveing the response from the NAS API in JSON format, it extracts the data and updates your Home-Assistant entities.
