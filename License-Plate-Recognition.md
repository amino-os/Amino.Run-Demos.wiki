## Overview
License Plate App (OpenAlpr) was successfully sapphirized to work both on device and server, all via Sapphire kernel.

1. License plate recognition app reads the plate information from the picture taken on Android.
2. You can choose to run the algorithm at device or cloud server.
3. The cloud docker image already exists and runs on AWS EC2. To build it on cloud server from source code, it needs different repository from android app repository.
4. License plate information is stored in the object and migrated via ExplicityMigrationDM between device and cloud server.
5. It assumes OpenVPN is installed in the client (Android device) and in the cloud server.

TODO: 
1. Code clean up.
2. Test whether it works with sapphire-core.jar instead of import.

## Source Code Branches
LicensePlateAndroid: This is source code to deploy the app into Android device.
LicensePlateServer: This is source code to deploy the algorithm on the server (e.g., Ubuntu at EC2).

## Installation instruction

Server (Ubuntu 16.0.4)

### Install OpenJDK
``` bash
sudo apt-get install openjdk-9-jdk (or java-8-openjdk-amd64)

# Export Java path
export PATH=$PATH:/usr/lib/jvm/java-9-openjdk-amd64/bin
export JAVA_HOME=/usr/lib/jvm/java-9-openjdk-amd64

# Edit environment in /etc/environment and /usr/environment 
(one of the above may not be needed).
JAVA_HOME="/usr/lib/jvm/java-9-openjdk-amd64"

# Also add the following to the path in environment file in ETC
/usr/lib:/usr/lib/jvm/java-9-openjdk-amd64/bin
```
### Install OpenAlpr

``` bash
# Install prerequisites
sudo apt-get install libopencv-dev libtesseract-dev git cmake build-essential libleptonica-dev
sudo apt-get install liblog4cplus-dev libcurl3-dev

# If using the daemon, install beanstalkd
sudo apt-get install beanstalkd

# Clone the latest code from GitHub
git clone https://github.com/openalpr/openalpr.git

# Setup the build directory
cd openalpr/src
mkdir build
cd build

# Replace the files in /src/bindings/java
1. Remove all files.
2. Copy the files from (https://github.com/sungwook-moon/openalpr/tree/2018-3-22-ChangJNIWrapperName)
This will ensure copying the files that match to Android app.

# setup the compile environment
cmake -DCMAKE_INSTALL_PREFIX:PATH=/usr -DCMAKE_INSTALL_SYSCONFDIR:PATH=/etc ..

# compile the library
make

# Install the binaries/libraries to your local system (prefix is /usr)
sudo make install

# Test the library
wget http://plates.openalpr.com/h786poj.jpg -O lp.jpg
alpr lp.jpg
```

### Run Sapphire kernel server for OpenAlpr
Make sure to swap [ec2-18-188-150-201.us-east-2.compute.amazonaws.com] with the host name of the machine it is running.
``` bash
# Run OMS
java -cp gson-2.8.2.jar:sapphire-core.jar:java.rmi.jar:apache.harmony.jar:classes.jar sapphire.oms.OMSServerImpl ec2-18-188-150-201.us-east-2.compute.amazonaws.com 22346 org.openalpr.AlprSapphireStart &

# Run Sapphire kernel
java -Djava.rmi.server.useCodebaseOnly=false -Djava.security.policy=./client.policy -cp gson-2.8.2.jar:sapphire-core.jar:java.rmi.jar:apache.harmony.jar:classes.jar sapphire.kernel.server.KernelServerImpl ec2-18-188-150-201.us-east-2.compute.amazonaws.com 31111 ec2-18-188-150-201.us-east-2.compute.amazonaws.com 22346 SERVER&

# You can create a simple script to run above with sleep time of 10 seconds in between.
```

## Experiment 
Note that this experiment results is with no optimization. The code that run experiments invokes new app entry for each call; thereby, leading to increased time. The latest code runs 2-3 seconds faster after initial call. This experiment result also does not include object movement between device and cloud server which was added later.

### Environment
#### Input image
Letter size paper which displays 50 vehicle license plates from various states in US.
#### Devices used in experiments
* Kindle: Amazon Kindle device
* Huawei phone: Huawei Mate 9 (flagship device)
* Cloud: AWS EC2 instance with 4GB memory
#### Image resize
All the pictures were resized not to have bigger than 1600px. Note that Kindle has 1600px so resize time was not skipped after simple size checking.
#### File upload
For processing at Cloud environment, the resized image is uploaded via Sapphire RMI call. Therefore, total time at Cloud had additional time for file transfer but not when it is processed at the device.
### Final Result
All the time is in seconds. Native call time indicates time it takes from calling the native (C++) code method for processing the image.

m: misc time

r: resize time

n: native call time

u: file upload time

1. Total time at device = m + r + n
2. Total time at cloud = m + r + u + n

For a device with average power (Kindle), Sapphire showed server side processing can be at least 4x faster even including the file uploading time.
For a powerful device (Huawei Mate), Sapphire showed server side processing can still be faster (~50%) despite a few seconds of file uploading time.

* Kindle

| | Kindle | Kindle w/Cloud |
| --- | --- | --- |
| Total Time | 43.61 | 10.67 |
| Resize Time | 0.17 | 0.18 |
| Upload Time | 0 | 2.29 |
| Native call time | 35.8 | 3.19 |
| # of Plates found | 45 | 47 |

* Huawei Mate 9

| | Huawei phone | Huawei Phone w/Cloud |
| --- | --- | --- |
| Total Time | 11.82 | 7.78 |
| Resize Time | 0.37 | 0.38 |
| Upload Time | 0 | 1.64 |
| Native call time | 9.06 | 3.61 |
| # of Plates found | 45 | 47 |

## TODO
Deployment manager that will decide where to process depending on the configuration.

## Update history
* (3/13/2018) Code was merged for device and server. Image is resized. Device can run Sapphire kernel.
* (2/28/2018) License plate works both on device and server.
* (2/2/2018) We moved on to use OpenAlpr as EasyPR is limited to a small box and Chinese plates only. OpenAlpr provides rich set of configuration with an ability to process multiple plates in a full size picture.
* (1/30/2018) We decided to go first with EasyPR which was tested to work. Processing speed is a core concern (takes short time) and needs to be tested with a large picture.

## Core Issues Considered
1. Short processing time: If processing takes very short time (e.g., less than 500 milliseconds), demo may not be meaningful. Bigger size of image can be considered for testing if processing time is reasonably slow.
2. Code offloading for OpenCV: It may not be feasible to serialize the object to push to the server due to its dependency on C++ library. In such a case, the server will have to start without preserved state.

### [Openalpr-android](https://github.com/SandroMachado/openalpr-android)
OpenALPR is an open source Automatic License Plate Recognition library written in C++ with bindings in C#, Java, Node.js, and Python. This project ports this library to Android. This is the app used in our final experiment.

This app provides many tweaking configurations that might affect accuracy and processing time including number of thread cores, max detection width/height, LBP frame increase and strictness. It currently supports US and EU plates but this may be configurable for other countries as well.

Configuration: assets/runtime-datea/openalpr.conf

### Previous processing time experiments per configuration
* Device used: [Huawei Mate 9 (launched at Jan 2017)](https://consumer.huawei.com/us/phones/mate9/specs/)
* Camera resolution: 20M pixels (5120*3840 - unclear whether the app uses this resolution)
* [1 Plate image URL](https://www.american-number-plate.com/images/Florida.jpg)
* [50 Plates image URL](http://i.ebayimg.com/images/i/310641361954-0-1/s-l1000.jpg)

#### Max resolution: 640*360
1. single plate, small center, ~1 sec
2. 50 plates, full fit, ~13 secs (misses 20 plates)

#### Max resolution: 1280*720 (default)
1. single plate, small center, ~5 sec
2. 50 plates, full fit, ~20 secs

#### Max resolution: 2560*1440
1. single plate, small center, 9 sec
2. 50 plates, small center, 20 sec (misses 23 plates)
3. 50 plates, medium center, 25 sec (misses 4 plates)
4. 50 plates, full fit, 25 sec (misses 6 plates)

#### Max resolution: 5120*3840
1. single plate, small center, 11 sec
2. single plate, full fit, 25 sec
3. 50 plates, medium center, 28 sec (misses 4 plates) 
4. 50 plates, full fit, 27 sec (misses 3 plates)

#### Other Notes
* Number of cores did not affect processing time.
* Detection strictness did not affect processing time.
