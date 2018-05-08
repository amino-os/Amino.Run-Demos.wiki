## Overview
Game of Go program is well considered as an area of AI/neural network application. Neural network AI typically requires intensive computation resources and presents the value of migrating computation to more capable places.

<br/>[Pachi](https://github.com/pasky/pachi) is one of the open-source desktop project able to leverage neural network for Go playing. With neural network in place, Pachi is about amateur level 1D (based on personal evaluation). [Android Pachi](https://github.com/Daimas/android-pachi) is an open-source Android project; its Pachi game engine is a bit out of date without neural network AI ability yet. 
 
<br/>Our goal is to convert the original Pachi android application (after bringing it up to date by porting the neural-network-enabled engine to ARM arch) to the one being able to render go plays on android device and cloud host both, to demonstrate the performance gain made by shifting computation to remote cloud host - all is done in transparent means which is one of the features of Sapphire model.

## Instructions of preparing demo system

### Server Requirement
Ubuntu 17.04 and above is required to run Caffe (deep learning framework) in cloud server.

#### Upgrade
For EC2, it is better to upgrade from 16.04. If network fails after upgrade, add a nameserver at /etc/resolv.conf (e.g., 8.8.8.8 - Google name server). You may also need to edit /etc/hosts and add 127.0.0.1 ip-172-31-1-233 (replace the latter IP address with your own private IP address assigned by EC2). Check /etc/NetworkManager/NetworkManager.conf whether it has dns=default.
#### Other Software
1. Install Docker-CE.
2. Install OpenVPN (refer to NAT document in DCAP).
#### Docker Image
```bash
1. Update docker images of Go game to the server.
2. Update OMS and Cloud scripts to use the new VPN IP (e.g., 10.8.0.1).
3. Load the docker image: docker load < oms.img
```
### Install android-pachi application to android device
The target android device must be ARM based
build the android-pachi project and locate the application package (app-debug.apk);
run following adb commands
```bash
adb push app-debug.apk /data/local/tmp/
adb pm install -t /data/local/tmp/app-debug.apk
```
### Start OMS & Cloud node
Ensure the cloud node is of x86_64 (or AMD) arch, Ubuntu 17.x or later.
OMS and the cloud node are packaged as docker images for the sake of simplicity to run demo reliably.
To start OMS run:
```bash
docker run  -p 22343:22343 -p 35459:35459 -e OMS_HOST=<OMS-machine-ip-addr> pachi-demo-oms:0.2 bash -c 'cd /data && /data/start-oms.go2.sh'
```
To start the cloud node,
```bash
docker run -p 22345:22345 -p 35455:35455 -e OMS_HOST=<OMS-machine-ip-addr> -e CLOUD_HOST=<Cloud-node-ip-addr> pachi-demo-cloud:1.1 bash -c 'cd /data && ./start-ubuntu-ks.go2.sh'
```

## Experiment
### Environment
Very minimum system - 1 OMS node + 1 cloud host node + 1 android device  
#### Android device
Amazon Kindle Fire tablet
2 ARM cores
1GB RAM

Huawei Mate 9 (for comparison purpose)
4 ARM cores
4GB RAM

Go game engine built for armeabi
#### OMS node
running on Lenovo ideapad 320 (4 AMD cores, 4GB RAM)<br/>
Ubuntu Linux 17.10
#### Cloud host
sharing the laptop of OMS node<br/>
Go game engine built for x86_64 
#### Other significant configuration
Neural network simulation: 5000-15000; search thread number: 4 (same on android device & cloud host)
### Performance Results
| | Kindle tablet| Huawei Mate 9 phone | Cloud Host |
| --- | --- | --- | --- |
| time to take for best move | 19 seconds | 6-7 seconds | 5-6 seconds |
