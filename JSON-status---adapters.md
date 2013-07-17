GET /subscriptions
```
{ "entries" : [ { "channel" : "Channel",
        "errors" : 0,
        "hostname" : "192.168.1.200",
        "id" : 8449,
        "service" : "s460/: 000 kHz Horizontal",
        "start" : 1361152636,
        "state" : "Testing",
        "title" : "XBMC Media Center"
      } ] }
```

GET /tv/adapter
```
{ "entries" : [ { "ber" : 0,
        "currentMux" : ": 000 kHz Horizontal",
        "deliverySystem" : "DVB-S",
        "devicename" : "Conexant CX24116/CX24118",
        "freqMax" : 2150000,
        "freqMin" : 950000,
        "freqStep" : 1011,
        "hostconnection" : "PCI",
        "identifier" : "_dev_dvb_adapter0_Conexant_CX24116_CX241",
        "initialMuxes" : 0,
        "muxes" : 15,
        "name" : "s460",
        "path" : "/dev/dvb/adapter0",
        "satConf" : 1,
        "services" : 351,
        "signal" : 90,
        "snr" : 0,
        "symrateMax" : 45000000,
        "symrateMin" : 1000000,
        "type" : "dvb",
        "unc" : 0,
        "uncavg" : 0
      },
      { "ber" : 0,
        "currentMux" : "",
        "deliverySystem" : "DVB-S",
        "devicename" : "Montage Technology DS3000/TS2020",
        "freqMax" : 2150000,
        "freqMin" : 950000,
        "freqStep" : 1011,
        "hostconnection" : "USB (480 Mbit/s)",
        "identifier" : "_dev_dvb_adapter1_Montage_Technology_DS3000_TS2020",
        "initialMuxes" : 0,
        "muxes" : 16,
        "name" : "s480 usb port2",
        "path" : "/dev/dvb/adapter1",
        "satConf" : 1,
        "services" : 380,
        "signal" : 0,
        "snr" : 0,
        "symrateMax" : 45000000,
        "symrateMin" : 1000000,
        "type" : "dvb",
        "unc" : 0,
        "uncavg" : 0
      },
      { "ber" : 0,
        "currentMux" : "",
        "deliverySystem" : "DVB-S",
        "devicename" : "Montage Technology DS3000/TS2020",
        "freqMax" : 2150000,
        "freqMin" : 950000,
        "freqStep" : 1011,
        "hostconnection" : "USB (480 Mbit/s)",
        "identifier" : "_dev_dvb_adapter2_Montage_Technology_DS3000_TS2020",
        "initialMuxes" : 0,
        "muxes" : 0,
        "name" : "Montage Technology DS3000/TS2020",
        "path" : "/dev/dvb/adapter2",
        "satConf" : 1,
        "services" : 0,
        "signal" : 0,
        "snr" : 0,
        "symrateMax" : 45000000,
        "symrateMin" : 1000000,
        "type" : "dvb",
        "unc" : 0,
        "uncavg" : 0
      },
      { "ber" : 0,
        "currentMux" : "",
        "identifier" : "_dev_dvb_adapter0_Montage_Technology_DS3000_TS2020",
        "initialMuxes" : 0,
        "muxes" : 0,
        "name" : "s480 usb port 1 nao usada",
        "services" : 0,
        "signal" : 0,
        "snr" : 0,
        "type" : "dvb",
        "unc" : 0,
        "uncavg" : 0
      }
    ] }
```

GET /dvb/satconf/_dev_dvb_adapter0_Conexant_CX24117_CX24132
```
{"entries": [{"identifier": "1","name": "Port 0 -"},{"identifier": "4","name": "Port 2 -"},{"identifier": "3","name": "Port 1 -"}]}
```

POST /dvb/muxes/_dev_dvb_adapter0_Conexant_CX24117_CX24132
op	get
```
{
    "entries": [
        {
            "adapterId": "_dev_dvb_adapter0_Conexant_CX24117_CX24132",
            "id": "_dev_dvb_adapter0_Conexant_CX24117_CX2413212476000_H",
            "enabled": 1,
            "network": " Satelite",
            "freq": "10,076,000 kHz",
            "mod": "27500 kBaud, SYS_DVBS, QPSK",
            "fe_status": "Ok",
            "pol": "Horizontal",
            "satconf": "3",
            "muxid": 42,
            "onid": 54,
            "quality": 100
        },
        
    ]
}
```
