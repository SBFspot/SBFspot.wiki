This wiki page gives you some troubleshooting tips when upload to PVOutput.org fails.    
(Work in progress...)

### Check the time of your inverter:    
`/usr/local/bin/sbfspot.3/SBFspot -v -nosql -nocsv -finq | grep -i time`    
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
When you have two inverters, separate each Serial:SID with a comma: `PVoutput_SID=2100123456:12345,2100654321:23456`    
Do not use the same SID for different Serial Numbers.    

**PVoutput_Key** is the 40 character API key.    
The SID and the API key can be found on the [PVOutput settings page](https://pvoutput.org/account.jsp)

### Check daemon logging:
First, check systemd log for possible issues:    
`journalctl -r -u SBFspotUpload.service`    

Depending on the setup, actual daemon logging is stored in `/home/pi/smadata/logs` or `/var/logs/sbfspot.3`    
`cat /var/logs/sbfspot.3/SBFspotUpload20200326.log`
```
[00:17:18] INFO: SBFspotUploadDaemon Version 2.0.0
[00:17:18] INFO: Starting Daemon...
[06:56:04] INFO: Uploading 2 datapoints, starting with 20200326,06:50,37547866,0,,,26.9,233.15 => OK (200)
[07:01:06] INFO: Uploading datapoint: 20200326,07:00,37547872,48,,,29.1,233.4 => OK (200)
[07:06:04] INFO: Uploading datapoint: 20200326,07:05,37547876,48,,,29.7,233.95 => OK (200)
```
If the log contains an ERROR, go to the "Possible Errors" section below

:exclamation: As from V3.9.6 (daemon V3.0.2) logging to file has been removed.

### Check data:
If the logfiles are empty or contain only `INFO: Starting Daemon...` you need to check the data    
Start SQLite3:
```
pi@sbfspot:~ $ sqlite3 /home/pi/smadata/SBFspot.db
SQLite version 3.27.2 2019-02-25 16:06:06
Enter ".help" for usage hints.
sqlite> 
```
Query for inverters and serial numbers
```
sqlite> select * from vwinverters;
2100123456|SB4000TL - 2100123456|SB 4000TL-20|03.01.05.R|2020-03-29 18:50:03|898|11816|37623641|39593.5|38484.5|OK|Closed|38.31
```
Query for daydata: (you should see most recent data)
```
sqlite> select * from vwdaydata order by timestamp desc limit 5;
2020-03-29 18:50:00|SB4000TL - 2100123456|SB 4000TL-20|2100123456|37638884|12|
2020-03-29 18:45:00|SB4000TL - 2100123456|SB 4000TL-20|2100123456|37638883|24|
2020-03-29 18:40:00|SB4000TL - 2100123456|SB 4000TL-20|2100123456|37638881|48|
2020-03-29 18:35:00|SB4000TL - 2100123456|SB 4000TL-20|2100123456|37638877|72|
2020-03-29 18:30:00|SB4000TL - 2100123456|SB 4000TL-20|2100123456|37638871|120|
```
Query PVOutput upload data: (Replace Serial with yours or comment out with --)    
You should see at least 1 record
``` SQL
SELECT strftime('%Y%m%d,%H:%M',TimeStamp) DTTM,V1,V2,V3,V4,V5,V6,V7,V8,V9,V10,V11,V12
FROM [vwPvoData]
WHERE TimeStamp>DATE(DATE(),'-14 day')
    AND PVoutput IS NULL
--  AND Serial=2100123456
ORDER BY TimeStamp
LIMIT 5;
```
MySQL/MariaDB version:
``` SQL
SELECT DATE_FORMAT(Timestamp,'%Y%m%d,%H:%i') DTTM,V1,V2,V3,V4,V5,V6,V7,V8,V9,V10,V11,V12
FROM vwPvoData
WHERE TimeStamp>NOW()-INTERVAL 14 DAY
    AND PVoutput IS NULL
--  AND Serial=2100123456
ORDER BY TimeStamp
LIMIT 5;
```

## Possible Errors
### Power value too high for system size
```
[16:58:04] ERROR: Uploading 100 datapoints, starting with 20190725,07:05,12948472,155381676,,,9.7,231.24 Bad request 400: Power value [155381676] too high for system size [3712]
```
PVOutput detected a too high power value for your system and refuses the data. Remove the value from the DayData table:    
(TODO: add query)    
See [workaround](https://github.com/SBFspot/SBFspot/issues/137#issuecomment-341902473)

### addBatchStatus() returned Couldn't resolve host name
This is a (temporary) network error. Fix network issue or wait. Daemon will resume upload when possible.

### addBatchStatus() returned Timeout was reached
This is a (temporary) network error. Fix network issue or wait. Daemon will resume upload when possible.

### addBatchStatus() returned Couldn't connect to server
This is a (temporary) network error. Fix network issue or wait. Daemon will resume upload when possible.

### 'SystemName' is not yet member of SBFspot Team. Consider joining at [pvoutput.org/listteam.jsp](https://pvoutput.org/listteam.jsp?tid=613)
This is not an error. Just a gentle reminder to join the [SBFspot Team](https://pvoutput.org/team.jsp?o=c&d=desc)

