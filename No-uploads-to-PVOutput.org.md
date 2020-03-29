## This page is "Under Construction"

### Check the time of your inverter:    
`/usr/local/bin/sbfspot.3/SBFspot -v -nosql -nocsv -finq`    
```
Current Inverter Time: 27/03/2020 21:46:16
```
To set correct time for Bluetooth connected inverters, execute `SBFspot -settime`. Unfortunately, this command doesn't work on all inverters. In that case, you can use [SunnyExplorer for Windows](https://www.sma.de/en/products/monitoring-control/sunny-explorer.html)
Speedwire/Webconnect connected inverters should get their date/time from the network.

### Check run status of daemon:    
`sudo systemctl status SBFspotUpload`   
```
● SBFspotUpload.service - SBFspot Upload Daemon
   Loaded: loaded (/usr/local/bin/sbfspot.3/SBFspotUpload.service; enabled; vendor preset: enabled)
   Active: active (running) since Tue 2020-03-03 16:47:13 UTC; 2 days ago
 Main PID: 10754 (SBFspotUploadDa)
    Tasks: 1 (limit: 1109)
   CGroup: /system.slice/SBFspotUpload.service
           └─10754 /usr/local/bin/sbfspot.3/SBFspotUploadDaemon

Mar 03 16:47:13 raspberrypi systemd[1]: Started SBFspot Upload Daemon.
```
### Check Config:
Two configuration settings are important for correct uploading to PVOutput.org
```
PVoutput_SID=2100123456:12345
PVoutput_Key=0123456789abcdefcafecafe0123456789abcdef
```
**PVoutput_SID** is a combination of your inverter's serial number and your PVOutput.org System ID (SID). If you have a typo in one of them, nothing gets uploaded.    

**PVoutput_Key** is the 40 character API key.    
The SID and the API key can be found on the [PVOutput settings page](https://pvoutput.org/account.jsp)

### Check daemon logging:


