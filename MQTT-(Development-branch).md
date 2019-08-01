# Quick reference for SBFspot MQTT

**Install required packages to build SBFspot MQTT (V3.6.x)**

    sudo apt-get update
    sudo apt-get -y install git

**Get a local copy of the MQTT development branch**

    git clone --single-branch -b dev_mqtt https://github.com/SBFspot/SBFspot.git
    sudo apt-get -y --no-install-recommends install bluetooth libbluetooth-dev
    sudo apt-get -y install libboost-date-time-dev libboost-system-dev libboost-filesystem-dev libboost-regex-dev
    sudo apt-get -y install sqlite3 libsqlite3-dev

**Build SBFspot 3.6.x**

    cd SBFspot/SBFspot
    make sqlite

**Install MQTT broker (optional if you have already a broker running)**

    sudo apt-get -y install mosquitto

**Install mosquitto_sub and mosquitto_pub clients (mandatory - dependency for SBFspot)**

    sudo apt-get -y install mosquitto-clients

**Modify SBFspot.cfg (see example file is source folder)**

```
# Full path to mosquitto_pub executable
MQTT_Publisher=/usr/bin/mosquitto_pub

# IP address or DNS name of MQTT Broker
MQTT_Host=test.mosquitto.org

# Topic Name
# When using public broker like test.mosquitto.org make sure to define a unique topic name
# to avoid you receive data of another SBFspot user. 
MQTT_Topic=sbfspot

# Format of message to be sent
MQTT_MessageFormat={key}:{value};

# Mandatory arguments for mosquitto_pub executable
MQTT_PublisherArgs=-h {host} -t {topic} -m "{message}"

# Data to be published (comma delimited)
MQTT_Data=Timestamp,InvSerial,InvName,InvStatus,InvTemperature,InvGridRelay,EToday,ETotal,PACTot,UDC1,UDC2,IDC1,IDC2,PDC1,PDC2
```

**Subscribe to 'sbfspot' topic**

    mosquitto_sub -d -h test.mosquitto.org -t sbfspot

```
Client mosqsub|24333-sbfspot sending CONNECT
Client mosqsub|24333-sbfspot received CONNACK (0)
Client mosqsub|24333-sbfspot sending SUBSCRIBE (Mid: 1, Topic: sbfspot, QoS: 0)
Client mosqsub|24333-sbfspot received SUBACK
Subscribed (mid: 1): 0
```
⭐️ 2019-AUG-01: For the moment I can't connect to `test.mosquitto.org`   
Here's another one: `broker.hivemq.com`

❗️ **Warning:** In this example I use a public test broker. Don't use this in production.
When using this public broker, use a unique topic (e.g. sbfspot_123456789 where 123456789 is your inverter serial number)

**Run SBFspot**

    ./SBFspot -v5 -mqtt

```
Client mosqsub|24333-sbfspot received PUBLISH (d0, q0, r0, m0, 'sbfspot', ... (257 bytes))
Timestamp:29/07/2019 12:06:09;InvSerial:210027****;InvName:SB4000TL - 210027****;InvStatus:Ok;InvTemperature:46.730;InvGridRelay:Closed;EToday:3.134;ETotal:35584.849;PACTot:2153.000;UDC1:337.180;UDC2:164.320;IDC1:4.488;IDC2:4.431;PDC1:1513.000;PDC2:727.000;
```

💥 If you find an error in the procedure or have an idea for improvement, please let me know!
