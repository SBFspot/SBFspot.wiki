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
   Active: active (running) since Sun 2020-03-08 18:41:57 CET; 2 weeks 5 days ago
 Main PID: 23326 (SBFspotUploadDa)
    Tasks: 1 (limit: 2200)
   Memory: 7.9M
   CGroup: /system.slice/SBFspotUpload.service
           └─23326 /usr/local/bin/sbfspot.3/SBFspotUploadDaemon

Warning: Journal has been rotated since unit was started. Log output is incomplete or unavailable.
```
