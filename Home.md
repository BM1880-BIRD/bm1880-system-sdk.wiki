# INTRODUCTION

## Overview

The BMNNSDK（BitMain Neural Network SDK）is the BitMain’s proprietary deep learning SDK based on BM AI chip, with its powerful tools, you can deploy the deep learning application in the runtime environment on compatible neural network compute device like the Bitmain sophon Neural Network Stick(NNS) or Edge Developer Board(EDB), and deliver the maximum inference throughput and efficiency. 

BMNNSDK include BMNet and BMRuntime, BMNet is the deep neural network compiler for TPU processor, it can effectively map the neural network algorithm to the TPU instruction. BMRuntime provides a set of programming interfaces through library, which abstract away the details of underlying hardware implementations, it makes the power of TPU become easily accessible to application via a simple set of C/C++ APIs.

The following diagram shows the typical workflow for development with the BMNNSDK

![img](https://developer-assets.sophon.cn/sophon-developer-prod/editor/19/05/07/18/5cd162bc610f7.jpg)

 Typical workflow for development



**Compilation:**

BMNNSDK has two kinds of compilation, the first one is to use BMNet compiler provided by bitmain to compile and deploy. The other one, implement the BM kernel or the kernel on CPU, which is not supported by TPU. 

**Development:**

We provide developers with Linux package or compressed package for development, which integrated the tools and libraries required for BMNNSDK, developers can use it to develop the deep learning application. 

**Deployment:**

The compiled network and the deep learning application can be deployed through BMRuntime after integrated. In the deployed process, you can use the BMNet inference engine API interface for programming.

- ***Note that network training job does not utilize the BMNNSDK, and not support on NNS and EDB***







## Documentation Overview

**Get Started**

Instructions for basic installation of the Neural Network Stick(NNS) and the Edge Developer Board(EDB) with BMNNSDK and the basic linux environment. The basic function test is also involved to confirm the developer environment works well or not.

**BMNNSDK Introduction**

Documentation for frameworks, architecture,  installation and function testing of BMNNSDK, as well as include the programming model of BMNNSDK.

**Frameworks**

Instructions for compiling Caffe networks for use with the BMNNSDK**.**

**Toolkit**

Documentations for the tools we delivered to developer, include BMNet compiler, BM_ONNC_Compiler and Quantization tool.

**BMNNSDK APIs**

Documentation for the BMNNSDK  API.

**Support**

Notifications, discussions and support information.



------

<div STYLE="page-break-after: always;"></div>



# GET STARTED

## Neural Network Stick

**Introduction**

**Product Overview**

The Bitmain Sophon Neural Network Stick (NNS) a fan less USB stick that designed for Deep Learning inference on various edge application. NNS is powered by high performance, low power Sophon BM1880 chip. BM1880 chip supports DNN/CNN/RNN/LSTM models or uniquely trained networks, and can perform facial detection, recognition, facial expression analysis, object detection, recognition, vehicle license plate recognition, voiceprint recognition, etc. The NNS enables traditional product with AI functions, and can be used in smart IPC, Robots, industrial PC, etc.

![img](https://developer-assets.sophon.cn/sophon-developer-prod/editor/19/05/07/18/5cd1630b1a63e.jpg)

Neural Network Stick (NNS)

**Product Features**

- Power and all data provided over a single USB type A port
- Supports DNN/CNN/RNN/LSTM models profiling, compiling and tuning
- Real-time inference in edge device
- Quickly deploy existing DNN/CNN/RNN/LSTM models or uniquely trained networks
- Features Bitmain SophonTM BM1880 with energy efficient DNN/CNN/RNN/LSTM processing

**Target AI functions**

- Facial detection (Frame by Frame), recognition and expression analysis, such as Age, Gender, etc.
- Human attributes and pose analysis
- Object detection and recognition
- Vehicle license plate recognition
- Voice print recognition

**Product Technical Specification**

| Processor                            | Sophon BM1880                                                |
| ------------------------------------ | ------------------------------------------------------------ |
| Supported Framework                  | Caffe, ONNX, Tensorflow, Pytorch                             |
| Supported AI Models                  | ResNet50, Yolo V2, GoogleNet V1, MobileNet v1&v2, SSD300, AlexNet, VGG16 |
| H.264 decoder, MJPEG encoder/decoder | 1x 1080p @60fps or 2x 1080p @30fps H.264 decoder, 75fps for FHD images |
| Connectivity                         | USB3.0/USB2.0 slave mode, Type A                             |
| Dimensions                           | 93.5*27*15mm                                                 |
| Operating environmental temperature  | 0 – 40C (commercial level)                                   |
| Hot plugin/plugoff                   | Yes                                                          |
| Certification                        | EMC/FCC/3C/CE                                                |
| Minimum system requirement           | X86_64 computer running Ubuntu 16.04 USB3.0 or USB2.0 port   |

**Toolkit**

- BMNet: Bitmain Compiler which can convert supported AI models to internal format accelerated by Sophon TPU.
- ONNX: Compiler which can convert ONNX format to internal format accelerated by Sophon TPU.
- Quantization Tool: Convert FP32 to INT8 and support calibration function.

**Get Started**

Setup the  Neural Network Stick (NNS) by following the steps provided below.

**Step 1: Prepare Your Equipment**

In USB mode, BMNNSDK is installed on the X86 host, and calling NNS’s computing for deep learning, the environment requirement are as follows.

![img](https://developer-assets.sophon.cn/sophon-developer-prod/editor/19/05/07/18/5cd16376a260d.jpg)



- Hardware environment: X86 host with usb type-A
- Bitmain Sophon Neural Network Stick (NNS)
- Operating system: Ubuntu* 16.04 operating system, or Ubuntu VirtualBox instance
- Package: libgoogle-glog-dev、libboost-all-dev、libprotobuf-dev, libusb-1.0-0-dev 
- Bitmain Sophon Neural Network Software Development Kit (SDK), such as **bmtap2-bm1880-usb-x.y.z.tar.gz**  you can download the compression package from <https://www.sophon.cn/drive/36.html>

![img](https://developer-assets.sophon.cn/sophon-developer-prod/editor/19/05/07/18/5cd164b470a8f.jpg)

**Step 2:Install the BMNNSDK**

You can execute below commands to install package

```
$ sudo apt-get install libgoogle-glog-dev libboost-all-dev libprotobuf-dev libusb-1.0-0-dev
```

There are two ways to install BMNSDK, you can have a choice

**Compression package  installation**

Compression package include installation script, please copy the compression package to x86, unzip and execute the script install.sh.

```
$ tar zxvf bmtap2-bm1880-usb-x.y.z.tar.gz
$ cd bmtap2-bm1880-usb-x.y.z
$ sudo ./install.sh
```

The script will install the BMNNSDK to default directory: /opt/bmtap2, and Symbolic Link will be created in the system content:

```
// you will see the installation folder in the/opt/bmtap2 after successful installation
$ ls /opt/bmtap2

// symbolic link will be found in /usr/bin、/usr/lib、/usr/include
$ ls -alh /usr/bin/bm*
$ ls –alh /usr/lib/bm*  
$ ls –alh /usr/include/bmtap2

// if the host has BM1880 NNS，you will find device fold in the directory/dev
$ ls /dev/ttyACM*
/dev/ttyACM0
```

To uninstall the BMNNSDK ,simply execute the uninstall script in the installation directory.

```
$ sudo /opt/bmtap2/bm1880-usb-x.y.z/uninstall.sh
```

**Step 3: Basic function testing**

After installation the SDK, you can estimate whether the software and hardware environment is normal by running the test program in the installation directory(the file system needs to support bash for script execution correctly).

The Basic function testing use the network model and data include in the installation package for Neural Network inference, the test results will be output to the out subdirectory of the current directory, please make sure that the user has the write rights to the current directory.

```
$ source /opt/bmtap2/bm1880-<Mode>-x.y.z /test/test_bmnet.sh
$ mkdir out
$ run_test_bmnet_bm1880
```

The test results are as follow:

```
# run_test_bmnet_bm1880 
begin to test net: mtcnn det1 <1,3,12,12>
<CMD> test_bmnet_bmodel /opt/bmtap2/bm1880-usb_1.0.1/test/../models/mtcnn/det1_input_1_3_12_12.bin /opt/bmtap2/bm1880-usb_1.0.1/test/../models/mtcnn/det1_1_3_12_12.bmodel out//det1_output.bin 1 3 12 12 
input size: 432
WARNING: Logging before InitGoogleLogging() is written to STDERR
I1026 19:41:03.865362  2635 bm_firmware.cpp:76] check firmware status ...
I1026 19:41:03.865628  2635 bm_firmware.cpp:82] firmware loading ...
I1026 19:41:03.929674  2635 bm_firmware.cpp:47] firmware load success
I1026 19:41:08.937716  2635 bm_firmware.cpp:98] firmware is running
I1026 19:41:08.937757  2635 bm_device.cpp:104] device[0] opened,gmem_size : 0x40000000
output size:6
outputs[0]: [1,4,1,1], "conv4-2"
outputs[1]: [1,2,1,1], "conv4-1"
test_bmnet_bmodel: load 107 us, run 106 us, read 76 us
('/opt/bmtap2/bm1880-usb_1.0.1/test/../models/mtcnn/det1_output_1_3_12_12_ref.bin', ' vs. ', 'out//det1_output.bin')
Result matched @ epsilon = 0.000000
 det1<1,3,12,12> passed
begin to test net: mobilenet mobilenet <1,3,224,224>
<CMD> test_bmnet_bmodel /opt/bmtap2/bm1880-usb_1.0.1/test/../models/mobilenet/mobilenet_input_1_3_224_224.bin /opt/bmtap2/bm1880-usb_1.0.1/test/../models/mobilenet/mobilenet_1_3_224_224.bmodel out//mobilenet_output.bin 1 3 224 224 
input size: 150528
WARNING: Logging before InitGoogleLogging() is written to STDERR
I1026 19:41:09.092887  2662 bm_firmware.cpp:76] check firmware status ...
I1026 19:41:09.093133  2662 bm_firmware.cpp:85] firmware is running
I1026 19:41:09.093152  2662 bm_device.cpp:104] device[0] opened,gmem_size : 0x40000000
output size:1000
outputs[0]: [1,1000,1,1], "fc7"
test_bmnet_bmodel: load 3773 us, run 2820 us, read 222 us
('/opt/bmtap2/bm1880-usb_1.0.1/test/../models/mobilenet/mobilenet_output_1_3_224_224_ref.bin', ' vs. ', 'out//mobilenet_output.bin')
Result matched @ epsilon = 0.000000
 mobilenet<1,3,224,224> passed
test_bmnet_bm1880 success

```







## Edge Developer Board

**Introduction**

**Product Overview**

The Bitmain SophonTM Edge Developer Board(EDB) is designed for bringing powerful Deep Learning capability to various type of applications through its quick prototype development. Sophon Edge Developer Board is powered by BM1880, which equips tailored TPU supporting DNN/CNN/RNN/LSTM operations and models. The edge developer board is compatible with Linaro 96boards while supporting modules for Arduino and Raspberry Pi. Developers can leverage off-the-shelf modules and develop cutting edge DL/ML applications, like facial detection and recognition, facial expression analysis, object detection and recognition, vehicle license plate recognition, voiceprint recognition, etc.

![img](https://developer-assets.sophon.cn/sophon-developer-prod/editor/19/05/07/19/5cd16bb5abae4.jpg)

**Product Features**

- Supports DNN/CNN/RNN/LSTM models profiling, compiling and tuning
- Real-time inference in edge device
- Quickly deploy existing DNN/CNN/RNN/LSTM models or uniquely trained networks
- Features Bitmain SophonTM BM1880 with energy efficient DNN/CNN/RNN/LSTM processing
- Compatible to 96Boards Consumer Edition Spec.
- Support Caffe, ONNX, Pytorch, Tensorflow framework
- Support ResNet50, Yolo V2, GoogleNet V1, MobileNet v1/v2, SSD300, Alexnet, VGG16… etc

**Developer Board Specification**

| Processor                            | Sophon BM1880                                                |
| ------------------------------------ | ------------------------------------------------------------ |
| System Memory                        | LPDDR4 1GB                                                   |
| Flash Memory                         | 8GB eMMC + micro SD card slot                                |
| Connectivity                         | Gigabit Ethernet(RJ-45), Wi-Fi, Bluetooth                    |
| USB                                  | USB 3.0 x 3 (support camera, U-disk..etc)                    |
| I/O Expansion                        | 40-pin 96Boards low-speed expansion header                   |
| Audio                                | I2S x 2 (included in 40-pin header)                          |
| H.264 decoder, MJPEG encoder/decoder | 1x 1080p @60fps or 2x 1080p @30fps H.264 decoder, 75fps for FHD images |

**Toolkit**

- BMNet: Bitmain Compiler which can convert supported AI models to internal format accelerated by Sophon TPU.
- ONNX: Compiler which can convert ONNX format to internal format accelerated by Sophon TPU.
- Quantization Tool: Convert FP32 to INT8 and support calibration function

**Get Started**

Edge Developer Board(EDB) is designed to work in two mode, we called it USB mode and SoC mode.

Setup the Edge Developer Board(EDB) by following the steps provided below.



### USB Mode

**Step 1: Prepare Your Equipment**

In USB mode, Edge Developer Board(EDB) as a USB device role, BMNNSDK is installed on the X86 host, and calling EDB’s computing for deep learning, the environment requirement are as follows.

![img](https://developer-assets.sophon.cn/sophon-developer-prod/editor/19/05/07/19/5cd166da582b7.jpeg)

- Hardware environment: X86_64 host with usb port
- Bitmain SophonTM Edge Developer Board(EDB)
- Operating system: Ubuntu* 16.04 operating system, or Ubuntu VMware instance
- Package: libgoogle-glog-dev、libboost-all-dev、libprotobuf-dev, libusb-1.0-0-dev
- Bitmain Sophon Neural Network Software Development Kit (SDK), such as **bmtap2-bm1880-usb-x.y.z.tar.gz ,** you can download the compression package from <https://www.sophon.cn/drive/36.html>
- Set the DIP switch to bit[1:8]=11000001 to config the usb port work in device mode.

![img](https://developer-assets.sophon.cn/sophon-developer-prod/editor/19/05/07/19/5cd1710a4b9a5.jpg)

**Step 2:Install the BMNNSDK**

You can execute below commands to install package

```
$ sudo apt-get install libgoogle-glog-dev libboost-all-dev libprotobuf-dev libusb-1.0-0-dev
```

There are two ways to install BMNSDK, you can have a choice you like

**Compression package installation**

Compression package include installation script, please copy the compression package to x86, unzip and execute the script install.sh.



```
$ tar zxvf bmtap2-bm1880-usb-x.y.z.tar.gz
$ cd bmtap2-bm1880-usb-x.y.z
$ sudo ./install.sh
```

The script will install the BMNNSDK to default directory: /opt/bmtap2, and Symbolic Link will be created in the system content:



```
// you will see the installation folder in the/opt/bmtap2 after successful installation
$ ls /opt/bmtap2

// symbolic link will be found in /usr/bin、/usr/lib、/usr/include
$ ls -alh /usr/bin/bm*
$ ls –alh /usr/lib/bm*  
$ ls –alh /usr/include/bmtap2

// if the host has BM1880 NNS，you will find device fold in the directory/dev
$ ls /dev/ttyACM*
/dev/ttyACM0
```

To uninstall the BMNNSDK ,simply execute the uninstall script in the installation directory.



```
$ sudo /opt/bmtap2/bm1880-usb-x.y.z/uninstall.sh
```

**Step 3: Basic function testing**

The Basic function testing use the network model and data include in the installation package for Neural Network inference, the test results will be output to the out subdirectory of the current directory, please make sure that the user has the write rights to the current directory.

```
$ source /opt/bmtap2/bm1880-<Mode>-x.y.z /test/test_bmnet.sh
$ mkdir out
$ run_test_bmnet_bm1880
```

The test results are as follow:

```
# run_test_bmnet_bm1880 
begin to test net: mtcnn det1 <1,3,12,12>
<CMD> test_bmnet_bmodel /opt/bmtap2/bm1880-usb_1.0.1/test/../models/mtcnn/det1_input_1_3_12_12.bin /opt/bmtap2/bm1880-usb_1.0.1/test/../models/mtcnn/det1_1_3_12_12.bmodel out//det1_output.bin 1 3 12 12 
input size: 432
WARNING: Logging before InitGoogleLogging() is written to STDERR
I1026 19:41:03.865362  2635 bm_firmware.cpp:76] check firmware status ...
I1026 19:41:03.865628  2635 bm_firmware.cpp:82] firmware loading ...
I1026 19:41:03.929674  2635 bm_firmware.cpp:47] firmware load success
I1026 19:41:08.937716  2635 bm_firmware.cpp:98] firmware is running
I1026 19:41:08.937757  2635 bm_device.cpp:104] device[0] opened,gmem_size : 0x40000000
output size:6
outputs[0]: [1,4,1,1], "conv4-2"
outputs[1]: [1,2,1,1], "conv4-1"
test_bmnet_bmodel: load 107 us, run 106 us, read 76 us
('/opt/bmtap2/bm1880-usb_1.0.1/test/../models/mtcnn/det1_output_1_3_12_12_ref.bin', ' vs. ', 'out//det1_output.bin')
Result matched @ epsilon = 0.000000
 det1<1,3,12,12> passed
begin to test net: mobilenet mobilenet <1,3,224,224>
<CMD> test_bmnet_bmodel /opt/bmtap2/bm1880-usb_1.0.1/test/../models/mobilenet/mobilenet_input_1_3_224_224.bin /opt/bmtap2/bm1880-usb_1.0.1/test/../models/mobilenet/mobilenet_1_3_224_224.bmodel out//mobilenet_output.bin 1 3 224 224 
input size: 150528
WARNING: Logging before InitGoogleLogging() is written to STDERR
I1026 19:41:09.092887  2662 bm_firmware.cpp:76] check firmware status ...
I1026 19:41:09.093133  2662 bm_firmware.cpp:85] firmware is running
I1026 19:41:09.093152  2662 bm_device.cpp:104] device[0] opened,gmem_size : 0x40000000
output size:1000
outputs[0]: [1,1000,1,1], "fc7"
test_bmnet_bmodel: load 3773 us, run 2820 us, read 222 us
('/opt/bmtap2/bm1880-usb_1.0.1/test/../models/mobilenet/mobilenet_output_1_3_224_224_ref.bin', ' vs. ', 'out//mobilenet_output.bin')
Result matched @ epsilon = 0.000000
 mobilenet<1,3,224,224> passed
test_bmnet_bm1880 success

```

### SoC Mode

**Step 1: Prepare Your Equipment**

In SoC mode, EDB works as a host role, BMNNSDK is installed on the BM1880 Edge Developer Board(EDB), use the computing resources on the BM1880 SoC board to accelerate the deep learning calculation. 

![img](https://developer-assets.sophon.cn/sophon-developer-prod/editor/19/05/07/19/5cd1726a617e0.jpg)

**Step 2:Install the BMNNSDK**

The environment requirements are as follows.

- Hardware environment：
  - BM1880 Edge Developer Board(EDB) 
  - 5V@2A or 12V@2A power adapter
- Operating system：BM1880 Linux Release(You can download from:<https://www.sophon.cn/drive/36.html> or use the git clone command below)
- Set the DIP switch to bit[1:8]=10100010 to config the usb OTG port work in host mode.(SD boot mode)

```
https://github.com/BM1880-BIRD/bm1880-system-sdk.git
```

and now, BMNNSDK soc mode had included in bm1880-system-sdk, while you setup the linux environment finished, the BMNNSDK soc mode installed also.

**Step 3: Basic function testing**

The Basic function testing use the network model and data include in the installation package for Neural Network inference, the test results will be output to the out subdirectory of the current directory, please make sure that the user has the write rights to the current directory.

```
git clone https://github.com/BM1880-BIRD/bm1880-ai-demo-program.git
```

copy bmtap2-bm1880-soc_basic_test folder to rootfs of bm1880 edge development board, and then

```
ldconfig
cd /system/data
./load_driver.sh
cd bmtap2-bm1880-soc_basic_test/test
./test_bmnet.sh
```

The test results are as follow:

```
 ./test_bmnet.sh                                              
BMNET_OUT_PATH = out/                                                                                    
begin to test net: mtcnn det1 <1,3,12,12>                                                                
<CMD> ../bin/test_bmnet_bmodel /workspace/bmtap2-bm1880-soc_1.0.3.1/test/../models/mtcnn/det1_input_1_3_ 
Runtime Version : [1.0.3]                                                                                
input size: 432                                                                                          
output size:6                                                                                            
outputs[0]: [1,4,1,1], "conv4-2"                                                                         
outputs[1]: [1,2,1,1], "conv4-1"                                                                         
test_bmnet_bmodel: load 5 us, run 85 us, read 9 us                                                       
WARNING: Logging before InitGoogleLogging() is written to STDERR                                         
I0101 09:18:24.895155   360 bm_device_soc.cpp:216] device[0] closed                                      
*** Similarity: 1.0 (6/6)                                                                                
 det1<1,3,12,12> passed                                                                                  
begin to test net: mobilenet mobilenet <1,3,224,224>                                                     
<CMD> ../bin/test_bmnet_bmodel /workspace/bmtap2-bm1880-soc_1.0.3.1/test/../models/mobilenet/mobilenet_i 
Runtime Version : [1.0.3]                                                                                
input size: 150528                                                                                       
output size:1000                                                                                         
outputs[0]: [1,1000,1,1], "fc7"                                                                          
test_bmnet_bmodel: load 114 us, run 2566 us, read 11 us                                                  
WARNING: Logging before InitGoogleLogging() is written to STDERR                                         
I0101 09:18:24.947519   362 bm_device_soc.cpp:216] device[0] closed                                      
*** Similarity: 1.0 (1000/1000)                                                                          
 mobilenet<1,3,224,224> passed                                                                           
test_bmnet_bm1880 success          
```

#### Setup EDB's Linux SDK

Following steps will show you how to get, build the bm1880 system SDK, and also give you the instructions to download the image to board.

1. To download the latest version of the **bm1880 system sdk** , please visit the website below：

Loading Embed<https://github.com/BM1880-BIRD/bm1880-system-sdk>

2. And follow the [README.md](https://github.com/BM1880-BIRD/bm1880-system-sdk/blob/master/README.md) file to build the bm1880 system sdk, you can get the eMMC boot Images and SD card boot images while the source code built successfully. And then you can start to download the images you built to the bm1880 Edge Development Board(EDB).

BM1880 Edge Development Board(EDB) can support two boot modes and you can select it by setting the switch on board



#### Boot Modes

EDB supports SD boot, eMMC boot, Boot modes can be selected by setting the switch SW1

![img](https://developer-assets.sophon.cn/sophon-developer-prod/editor/19/05/07/19/5cd172d1a533a.jpg)

- BOOT_SEL[1:8] = 10100010: EDB boot the system SDK from SD card.
- BOOT_SEL[1:8] = 10000010: EDB boot the system SDK from eMMC.

**SD Boot**

​    (1)  Get the Images for SD boot

You can see the following files in your bm1880-system-sdk folder while you build the source code succesfully. For SD boot mode, you will use fip.bin, rootfs and sdboot.itb.

```
$ tree -L 2 bm1880-system-sdk/install/soc_bm1880_asic_edb/
install/soc_bm1880_asic_edb/

//Images for eMMC boot
├── bm1880_emmc_dl_v1p1
│   ├── bm1880_emmc_download.py
│   ├── bm_dl_magic.bin
│   ├── bm_usb_util
│   ├── emmc.tar.gz
│   ├── fip.bin
│   ├── prg.bin
│   ├── ramboot_mini.itb

//Images for SD card boot
├── fip.bin
├── rootfs
├── sdboot.itb
```

​    (2)Make images for SD boot

You need prepare one TF-card, maybe you need a TF-card reader to insert the TF-card to you ubuntu16.04 PC. 

Before insert TF-card to your ubuntu16.04 x86_64 pc, you can have a check:

```
$ ls /dev/sd*
/dev/sda
```

After insert it in your pc, check it again

```
$ ls /dev/sd*
/dev/sda  /dev/sdc  /dev/sdc1

```

You can find the device node of your TF-card, name is **/dev/sdc**, now we can start to format the TF-card to two partitions we need.

```
$ sudo apt install expect
$ cd ./bm1880-system-sdk/build/sd_tools/
$ sudo ./sd_creat_rootfs_sd.sh /dev/sdc
umount /dev/sdc*
umount: /dev/sdc: not mounted
args: /dev/sdc +128M +3072M 
spawn fdisk /dev/sdc

Welcome to fdisk (util-linux 2.27.1).
Changes will remain in memory only, until you decide to write them.
Be careful before using the write command.

Command (m for help): d
Partition number (1,2, default 2): 

Partition 2 has been deleted.

Command (m for help): d
Selected partition 1
Partition 1 has been deleted.

Command (m for help): d
No partition is defined yet!
Could not delete partition 1

Command (m for help): o

Created a new DOS disklabel with disk identifier 0x9bbd8a4f.

Command (m for help): n
Partition type
   p   primary (0 primary, 0 extended, 4 free)
   e   extended (container for logical partitions)
Select (default p): p
Partition number (1-4, default 1): 
First sector (2048-124735487, default 2048): 
Last sector, +sectors or +size{K,M,G,T,P} (2048-124735487, default 124735487): +128M

Created a new partition 1 of type 'Linux' and of size 128 MiB.

Command (m for help): n
Partition type
   p   primary (1 primary, 0 extended, 3 free)
   e   extended (container for logical partitions)
Select (default p): p
Partition number (2-4, default 2): 
First sector (264192-124735487, default 264192): 
Last sector, +sectors or +size{K,M,G,T,P} (264192-124735487, default 124735487): +3072M

Created a new partition 2 of type 'Linux' and of size 3 GiB.

Command (m for help): w
The partition table has been altered.
Calling ioctl() to re-read partition table.
Syncing disks.

mkfs.vfat /dev/sdc1
mkfs.fat 3.0.28 (2015-05-16)
mlabel -i /dev/sdc1 ::IMAGES
mkfs.ext4 /dev/sdc2 -F
mke2fs 1.42.13 (17-May-2015)
/dev/sdc2 contains a ext4 file system labelled 'rootfs'
	last mounted on /media/hinton/rootfs on Sat Mar  9 10:59:03 2019
Creating filesystem with 786432 4k blocks and 196608 inodes
Filesystem UUID: 8b6ee338-bd57-4ca8-b6b1-2821b9f8d3a1
Superblock backups stored on blocks: 
	32768, 98304, 163840, 229376, 294912

Allocating group tables: done                            
Writing inode tables: done                            
Creating journal (16384 blocks): done
Writing superblocks and filesystem accounting information: done 

e2label /dev/sdc2 rootfs
```

Run commands to check whether the partitions are correct,  it is correct when you see the directories named IMAGES and rootfs.

```
$ sudo fdisk -l /dev/sdb
/dev/sdc1 on /media/[your user name]/IMAGES type vfat 
/dev/sdc2 on /media/[your user name]/rootfs type ext4
```

Copy files two these partitions

```
$ cd ./bm1880-system-sdk/install/soc_bm1880_asic_edb
$ ls
bl2.bin  bl31.bin  bm1880_emmc_dl_v1p1  fip.bin  rootfs  sdboot.itb

$ sudo cp -rf ./rootfs/* /media/[your username]/rootfs
$ sudo cp fip.bin /media/[your username]/IMAGES/
$ sudo cp sdboot.itb /media/[your username]/IMAGES/
$ sync
```

Unplug the TF-card from you pc and insert it to bm1880 edge development board.  

Select boot mode as SD boot by setting the DIP switch to 10100010, the state ON means 1.

Connect the UART cable to pc to watch the boot log and visit linux shell on bm1880 edge development board

![img](https://developer-assets.sophon.cn/sophon-developer-prod/editor/19/05/07/20/5cd1737524190.jpg)

Install minicom as the terminal to watch log and run shell commands on EDB.

```
$ sudo apt-get install minicom
$ sudo gedit /etc/minicom/minirc.dfl
// config to this:
# Machine-generated file - use "minicom -s" to change parameters.
pu port             /dev/ttyUSB0
pu rtscts           No 

$ sudo minicom

Welcome to minicom 2.7

OPTIONS: I18n 
Compiled on Nov 15 2018, 20:18:47.
Port /dev/ttyUSB0, 11:23:16

Press CTRL-A Z for help on special keys

```

Power on the board you will see the boot log

```
NOTICE:  Locate FIP in SD FAT
NOTICE:  Locate FIP in SD FAT
NOTICE:  BL1: Booting BL31
NOTICE:  BL31: bm1880_asic:v1.4(release):g4ab24be
NOTICE:  BL31: Built : 17:10:58, Mar  6 2019


U-Boot 2017.07 (Mar 09 2019 - 11:58:04 +0800) bitmain_bm1880

DRAM:  236 MiB
Relocation Offset is: 06b5c000
Relocating to 10eb5c000, new gd at 10e2dbe10, sp at 10e2d97e0
MMC:   sdhc@50100000: 0, sdhc@50101000: 1
Using default environment

In:    serial
Out:   serial
Err:   serial
Net:   phy detected at ADDR 1

Warning: ethernet@58008000 (eth0) using random MAC address - f6:0b:fc:22:08:56
eth0: ethernet@58008000
Hit any key to stop autoboot:  0 
....

[   15.047187] [0] usb 2-1: new SuperSpeed USB device number 2 using xhci-hcd
[   15.072192] [0] hub 2-1:1.0: USB hub found
[   15.076348] [0] hub 2-1:1.0: 4 ports detected
[   15.191160] [0] usb 1-1: new high-speed USB device number 2 using xhci-hcd
[   15.336198] [0] hub 1-1:1.0: USB hub found
[   15.340356] [0] hub 1-1:1.0: 4 ports detected
[   15.631158] [0] usb 1-1.4: new high-speed USB device number 3 using xhci-hcd
[   15.869389] [1] Bluetooth: hci0: rtl: examining hci_ver=08 hci_rev=000c lmp_ver=08 lmp_subver=8821
[   15.878358] [1] Bluetooth: hci0: rtl: loading rtl_bt/rtl8821a_config.bin
[   15.889757] [1] Bluetooth: hci0: rtl: loading rtl_bt/rtl8821a_fw.bin
[   15.901374] [1] Bluetooth: hci0: rom_version status=0 version=1
[   15.

```

Access linux shell on EDB

```
[   15.907350] [1] Bluetooth: cfg_sz 10, total size 21678
/ # 
/ # 
/ # ls
bin               init_kdump.sh     linuxrc           sbin
dev               init_ramboot.sh   lost+found        sys
etc               init_recovery.sh  mnt               system
home              init_roboot.sh    proc              tmp
init              init_sdboot.sh    root              usr
init_emmcboot.sh  lib               run               var
/ # 

```

**eMMC Boot**

(1)  Get the Images for eMMC boot

You can see the following files in your bm1880-system-sdk folder while you build the source code succesfully. For eMMC boot mode, you will use these files in the directiory of bm1880_emmc_dl_v1p1 .

```
$ tree -L 2 bm1880-system-sdk/install/soc_bm1880_asic_edb/
install/soc_bm1880_asic_edb/

//Images for eMMC boot
├── bm1880_emmc_dl_v1p1
│   ├── bm1880_emmc_download.py
│   ├── bm_dl_magic.bin
│   ├── bm_usb_util
│   ├── emmc.tar.gz
│   ├── fip.bin
│   ├── prg.bin
│   ├── ramboot_mini.itb
```

(2) Install the dependency for eMMC download tool

```
  $ sudo apt-get install libusb-1.0-0-dev
  $ sudo apt-get install python-pip
  $ sudo pip install pyusb
  $ sudo pip install pyserial
```

(3) Download image to eMMC

Now you can start the eMMC programming

1. Set the DIP switch to 10000001.
2. Connect uart port on EDB to you ubuntu PC (ubuntu16.04)with micro USB cable.
3. Run the eMMC download command, and the command wait...

```
$ cd /bm1880-system-sdk/install/soc_bm1880_asic_edb/bm1880_emmc_dl_v1p1
$ sudo python bm1880_emmc_download.py 
bm1880_emmc_download v1.1
Connecting to ROM code...
Wait for bm1880 USB Port: | 

```

4. Connect the USB male to male cable between ubuntu16.04 pc and the OTG usb port on your EDB. You can see the log for eMMC downloading:

```
USB VID:PID=30B1:1000 SER=123456789ABC LOCATION=1-1

bm_dl_magic.bin is 128 bytes
Send to address 0x4003000
--- 0.0 Seconds ---
Done
Sending prg.bin...
prg.bin is 82296 bytes
Send to address 0x4003000
--- 3.2 Seconds ---
Done
Jumping to prg.bin...
/dev/ttyACM1BM1880 USB port:  |    
USB VID:PID=30B1:1000 SER=123456789ABC LOCATION=1-1

Done
Sending FIP.bin...
fip.bin is 475483 bytes
Send to address 0x8003000
--- 3.42 Seconds ---
Done
Downloading FIP.bin to eMMC then reboot to uboot...
/dev/ttyACM0BM1880 USB port:  /     
USB VID:PID=30B1:1001 SER=123456789ABC LOCATION=1-1

Done
Sending ramboot_mini.itb...
ramboot_mini.itb is 8257058 bytes
Send to address 0x10f100000
--- 1.63 Seconds ---
Done
Booting linux in ramboot_mini.itb...
Doneing for BM1880 USB port:  /     
Sending emmc.tar.gz...
emmc.tar.gz is 224985262 bytes
Send to address 0x4003000
--- 9.75 Seconds ---
Done
Processing emmc.tar.gz and then reboot...
It takes about 120 seconds, please wait...
--- 168.44 Seconds ---
```

5. Re-power on the EDB, you will see the boot log from terminal(how  to use terminal to watch log pealse see the section SD Boot)

   

> ```
> Make sure the step 4  AFTER step 3.
> ```

> ```
> Note 2: (Ubuntu18.04 ONLY, JUST DO IT ONCE):  
> 
> Please add Bitmain USB PID/VID to filter list of modem manager using the following command:
> 
> 1. sudo vim /lib/udev/rules.d/78-mm-whitelist-internal-modem.rules
> ACTION!="add|change|move", GOTO="mm_whitelist_internal_modem_end"
> ATTRS{idVendor}=="30b1", ATTRS{idProduct}=="1000", ENV{ID_MM_DEVICE_IGNORE}="1"
> LABEL="mm_whitelist_internal_modem_end"
> ACTION!="add|change|move", GOTO="mm_whitelist_internal_modem_end"
> ATTRS{idVendor}=="30b1", ATTRS{idProduct}=="1001", ENV{ID_MM_DEVICE_IGNORE}="1"
> LABEL="mm_whitelist_internal_modem_end"
> ACTION!="add|change|move", GOTO="mm_whitelist_internal_modem_end"
> ATTRS{idVendor}=="30b1", ATTRS{idProduct}=="1003", ENV{ID_MM_DEVICE_IGNORE}="1"
> LABEL="mm_whitelist_internal_modem_end"
> ACTION!="add|change|move", GOTO="mm_whitelist_internal_modem_end"
> ATTRS{idVendor}=="0559", ATTRS{idProduct}=="1000", ENV{ID_MM_DEVICE_IGNORE}="1"
> LABEL="mm_whitelist_internal_modem_end"
> 2. sudo udevadm control --reload
> 3. sudo udevadm trigger
> ```





















## Neural Network Module

### Introduction

**Product Overview**

The Bitmain Sophon Neural Network Module (NNM) is a USB module that designed for Deep Learning inference on various edge application. NNM is powered by high performance, low power Sophon BM1880 chip. BM1880 chip supports DNN/CNN/RNN/LSTM models or uniquely trained networks, and can perform facial detection, recognition, facial expression analysis, object detection, recognition, vehicle license plate recognition, voiceprint recognition, etc. The NNM enables traditional product with AI functions, and can be used in smart IPC, Robots, industrial PC, etc.

![img](https://developer-assets.sophon.cn/sophon-developer-prod/editor/19/05/07/20/5cd17490692bf.jpg)

**Product Features**

- Power and all data provided over USB 9pin (pin width: 1.25mm) interface
- Supports DNN/CNN/RNN/LSTM models profiling, compiling and tuning
- Real-time inference in edge device Quickly deploy existing
- DNN/CNN/RNN/LSTM models or uniquely trained networks Features
- Sophon BM1880 with energy efficient DNN/CNN/RNN/LSTM processing

**Target AI Functions**

- Facial detection (Frame by Frame), recognition and expression analysis, such as Age, Gender, etc.
- Human attributes and pose analysis
- Object detection and recognition
- Vehicle license plate recognition
- Voice print recognition

**Product Technical Specification**

| Processor                            | Sophon BM1880                                                |
| ------------------------------------ | ------------------------------------------------------------ |
| Supported Framework                  | Caffe, ONNX, Tensorflow, Pytorch                             |
| Supported AI Models                  | ResNet50, Yolo V2, GoogleNet V1, MobileNet v1&v2, SSD300, AlexNet, VGG16 |
| H.264 decoder, MJPEG encoder/decoder | 1x 1080p @60fps or 2x 1080p @30fps H.264 decoder, 75fps for FHD images |
| Connectivity                         | USB 9pin (pin width: 1.25mm) interface                       |
| Dimensions                           | 38*38 mm                                                     |
| Operating environmental temperature  | 0 – 40C (commercial level)                                   |
| Hot plugin/plugoff                   | Yes                                                          |
| Certification                        | EMC/FCC/3C/CE                                                |
| Minimum system requirement           | X86_64 computer running Windows or Ubuntu USB3.0 or USB2.0 port |

**Toolkit**

- BMNet: Bitmain Compiler which can convert supported AI models to internal format accelerated by Sophon TPU.
- ONNX: Compiler which can convert ONNX format to internal format accelerated by Sophon TPU.
- Quantization Tool: Convert FP32 to INT8 and support calibration function.

### Get Started

You can freely downloaded the SDK package at BitMain website < https://sophon.cn/drive/36.html>

SDK Content Released package includes:

- bm_update.img
- bm_programmer.zip
- bm1880-system-sdk
- Demo program

Please check below links for more information.

- <https://sophon.cn/drive/36.html>
- <https://github.com/BM1880-BIRD/>

#### Setup Neural Network Module

Setup the Neural Network Module (NNM) by following the steps provided below.

**Step 1: Preparation**

Before you start, make sure you have the following:

- Ubuntu 16.04 operation system
- OpenCV 3.4.0 at Host PC
- bm1880 system sdk from [https://github.com/BM1880-BIRD/bm1880-system-sdk](https://github.com/BM1880-BIRD/bm1880-system-sdk/tree/master/middleware)
- Demo program from [https://github.com/BM1880-BIRD/bm1880-nnm-nne-development](https://github.com/BM1880-BIRD/bm1880-nnm-nne-development.git)
- BM1880 USB Module
- 3 pins UART cable
- The UART debug tool at HOST PC
- Python 2.7 at Host PC
- UVC Camera

**Step 2: Hardware Installation**

Connect BM1880 USB Module to the host via USB Type A interface, the HOST which is running Ubuntu 16.04 operation system will identify the USB module automatically, it will create one USB device node named /dev/ttyACM0 if connection succeed. You can check it by below command:

```
$ ls -al /dev/ttyACM0
crw-rw---- 1 root dialout 166, 0 十二 12 18:03 /dev/ttyACM0
```

**Step 3: Bring Up the Module**

Please connect the UART cable to module as below:

![img](https://developer-assets.sophon.cn/sophon-developer-prod/editor/19/05/07/20/5cd174d523fea.jpg)

Before starting downloading, it must install pyusb first on Ubuntu 16.04.

```
$ sudo apt-get install python-pip
$ pip install pyusb
```

Now we can start to download image to BM1880 USB module.

```
$ mkdir bm_tool
$ cd bm_tool
$ wget https://sophon-file.bitmain.com.cn/sophon-prod/drive/18/11/14/17/bm_programmer.zip
$ unzip bm_programmer.zip
$ cd bm_programmer
$ wget https://sophon-file.bitmain.com.cn/sophon-prod/drive/18/11/14/17/bm_update.img.zip
$ unzip bm_update.img.zip
$ sudo python2.7 bm1880_usb_dl.py
```

It will show:

```
Waiting for BM1880 USB port:  /
```

Plug BM1880 into PC, and it will start downloading.

```
bm_dl_magic.bin is 128 bytes  \
Send to address 0x4003000
--- 0.01 Seconds ---
--- 0.0062141418457 Seconds ---
prg.bin is 81272 bytes
Send to address 0x4003000
--- 0.15 Seconds ---
--- 0.1264564991 Seconds ---
u-boot.bin is 346159 bytest:  \
Send to address 0x108000000
--- 0.0 Seconds ---
--- 8.70227813721e-05 Seconds ---
bm_update.img is 558704128 bytes
Send to address 0x110000000
--- 4.62 Seconds ---
--- 0.0663626194 Seconds ---
Download complete
--- Reconnect 0.0 Seconds ---

--- 23.78 Seconds ---

```

It can check with BM1880 UART output.

```
U-Boot 2017.07-00005-g08e7a7b (Dec 10 2018 - 10:06:31 +0800) bitmain_bm1880, Build: jenkins-bm1880_nnm-24

DRAM:  236 MiB
Relocation Offset is: 06b65000
Relocating to 10eb65000, new gd at 10e2e4e10, sp at 10e2e27e0
MMC:   sdhc@50100000: 0, sdhc@50101000: 1
Using default environment

In:    serial
Out:   serial
Err:   serial
Net:   No ethernet found.
Hit any key to stop autoboot:  0
Total of 1 word(s) were the same
start_addr:0x110000000

header->magic:bm_pack
header->item_num:0x8
header->blksz:0x200
header->hdr_crc32:0xcfb9bc37

Check package header CRC...
calc crc32: 0xcfb9bc37
crc compare done!
        item->name:GPT
        item->size:0x4400
        item->offset:0x200
        item->md5:02f619c274558dbef989bddff3b66

GPT start...
GPT: blks:34, item_addr:0x110000200
done...
        item->name:FIP
        item->size:0x6a7c3
        item->offset:0x4800
        item->md5:bc6aa7753bfcd826c1dbb86afdc5452

FIP start...
sdhci_send_command: MMC: 0 busy timeout increasing to: 200 ms.
sdhci_send_command: MMC: 0 busy timeout increasing to: 400 ms.
done...
        item->name:BOOT
        item->size:0xb5136e
        item->offset:0x6f000
        item->md5:9c5515fefda35e5d5ecc06f5d6f834e

BOOT start...
done...
        item->name:RECOVERY
        item->size:0x4e5b56e
        item->offset:0xbc0400
        item->md5:f440e0ee24735f47a2446b75016c095

RECOVERY start...
done...
        item->name:ROOTFS

```

After done, it will boot into recovery mode. Type below command to boot into normal mode.

```
$ reboot -f
```

And it shows messages about the initialization of FD & FR

```
[   10.953805] jpu: loading out-of-tree module taints kernel.
[   10.959814] jpu_init
[   10.962104] jpu_probe
[   10.964402] [JPUDRV] : jpu base address get from platform driver base addr=0x50070000, virtualbase=0xffffff80089ea000, size=768
[   10.975875] [JPUDRV] : jpu control reg address get from defined base addr=0x50008008, virtualbase=0xffffff80089ec008, size=4
[   10.987093] [JPUDRV] : fail to get clock controller, but, do not treat as error,
[   10.994573] jpu irq number = 107
[   10.997803] [JPUDRV] : jpu irq number get from platform driver irq=0xf
[   11.004489] [JPUDRV] success to probe jpu device with reserved video memory phys_addr=0x130000000, base = 0xffffff8010000000, size = 0x8000000
[   11.017651] [JPUDRV] success to probe jpu device with reserved video memory phys_addr=0x130000000, base = 0xffffff8010000000
[   11.029154] end jpu_init result=0x0
chown: unknown user/group app:app
jdi_init(): fd = 4
jdi_get_instance_pool
iflag: expect: 0, actual: 0
cflag: expect: 18bf, actual: 8bd
lflag: expect: ffffffe4, actual: ffffffe4
oflag: expect: fffffffe, actual: fffffffe
in_baud: expected: 4111, actual: 13
out_baud: expected: 4111, actual: 13
get dev handle successful!
WARNING: Logging before InitGoogleLogging() is written to STDERR
I0101 08:00:11.714221   135 BmivaBmodel.cpp:29] Bmiva Bmodel init done!
I0101 08:00:11.714693   135 BmivaDevice.cpp:117] Bmiva device init done!
I0101 08:00:11.716369   135 BmivaBmodel.cpp:42] BmivaBmodel::RegisterBmnet path/usr/data/bmodel/tiny_ssh.bmodel
I0101 08:00:11.747866   135 BmivaBmodel.cpp:42] BmivaBmodel::RegisterBmnet path/usr/data/bmodel/det3.bmodel
I0101 08:00:11.762814   135 BmivaBmodel.cpp:42] BmivaBmodel::RegisterBmnet path/usr/data/bmodel/bmface.bmodel
I0101 08:00:12.627129   135 BmivaRecognizer.cpp:44] Bmiva recognizer initilized, model inex 2

```

### Build and Run Demo Program

**Step 1: Install OpenCV 3.4.0**

To build demo program, please make sure OpenCV 3.4.0 with libgtk2.0-dev is already installed. If not, follow below commands to finish OpenCV installation.

```
$ sudo apt-get install pkg-config
$ sudo apt-get install libgtk2.0-dev
$ mkdir opencv_src
$ cd opencv_src
$ wget https://github.com/opencv/opencv/archive/3.4.0.zip
$ unzip 3.4.0.zip
$ cd opencv-3.4.0/
$ mkdir build
$ cd build/
$ cmake ..
$ make -j4
$ sudo make install
```

**Step 2: Setup BM1880_AI_SDK**

To get BM1880_AI_SDK:

```
$ git clone https://github.com/BM1880-BIRD/bm1880-system-sdk.git
```

BM1880_AI_SDK is located in bm1880-sdk-v1.0/middleware.

**Step 3: Build demo program**

You can get demo source code by below command:

```
$ git clone https://github.com/BM1880-BIRD/bm1880-nnm-nne-development.git
```

Enter the folder of demo program and modify CMakeLists.txt.

```
$ cd bm1880-nnm-nne-development
$ vi CMakeLists.txt
```

Set AI_SDK_PATH to BM1880_AI_SDK folder, it should be bm1880-system-sdk/middleware.

For example:

```
set (AI_SDK_PATH /home/bmuser/bmprj/bm1880-system-sdk/middleware)
```

It is ready to build the application:

```
$ mkdir build
$ cmake -DTARGET=HOST . -Bbuild/host
$ make -C build/host
```

And the binary will be in build/host/bin.

**Step 4: Run Demo Program**

- Plug UVC webcam into PC.
- Plug BM1880 USB module into PC, it needs about 15 sec for FD&FR initialization.
- In PC, check the file is created automatically 

```
 /dev/ttyACM0
```

- Run command below, input an ID and press enter for the registration. After done, press Esc to exit.

```
$ sudo ./register_face
```

- Run command below , And then check the screen. It show the results.

```
$ sudo ./usb_host
```



------

<div STYLE="page-break-after: always;"></div>





# BMNNSDK INTRODUCTION

## Overview

**Get BMNNSDK**

**Defined Terms**

| **Terms** | **Description**                                              |
| --------- | ------------------------------------------------------------ |
| BM1880    | BitMain’s Device AI chip                                     |
| BMNNSDK   | BitMain’s proprietary deep learning SDK based on BM AI chip  |
| USB Mode  | one type of programming model                                |
| SoC Mode  | one type of programming model                                |
| CModel    | one type of programming model                                |
| BMRuntime | Is the TPU runtime system for neural network computing.      |
| BMKernel  | formatting users’ computation requests into hardware instructions |
| BMNet     | to quantify and compile the trained network.                 |
| BModel    | a deep neural network model format for BITMAIN TPU processors |



**License and Version**

**Copyright Policay**

BMNNSDK is BitMain’s original deep learning development kit.No part of this publication may be reproduced or transmitted in any form or by any means without the prior written permission of BitMain.

**Version**

The latest version is v1.0

**Support**

You can visit our forum (<https://developer.sophon.ai/forum/index.html>)to submit your issue or please send email to bmai@bitmain.com, if you have any issues or feedback related to BMNNSDK.   









 

## Framework  

### BMNNSDK Architecture

BMNNSDK（BitMain Neural Network SDK）is the BitMain’s proprietary deep learning SDK based on BM AI chip, with its powerful tools, you can deploy the deep learning application in the runtime environment, and deliver the maximum inference throughput and efficiency. BMNNSDK include BMNet and BMRuntime, BMNet is the deep neural network compiler for TPU processor, it can effectively map the neural network algorithm to the TPU instruction. BMRuntime provides a set of programming interfaces through library, which abstract away the details of underlying hardware implementations, it makes the power of TPU become easily accessible to application via a simple set of APIs.

![img](https://developer-assets.sophon.cn/sophon-developer-prod/editor/19/05/07/20/5cd176eb33927.jpg)



This picture shows the whole solution of deep neural network on BITMAIN TPU processors.

1)    Drivers: Drive TPU processor and provide APIs to access TPU processor.

2)    BMRuntime: Is the TPU runtime system for neural network computing.

3)    BMKernel: provide APIs to translate general neural network instructions to BitMain hardware instructions.

4)    BMNet: Provides tools to quantize and compile the trained model.

### BMRuntime Architecture

**Overview**

![img](https://developer-assets.sophon.cn/sophon-developer-prod/editor/19/05/07/20/5cd176515635e.jpg)

BMRuntime Architecture

BMRuntime is a library specifically designed for building high-performance neural networks applications, and these applications run on BITMAIN TPU processors (such as BM1682/BM1880). BMRuntime provides a serial of simple and flexible interfaces, which make the deployment of neural networks’ applications easy and efficient.

As an overview, the library provides many functions which can be classified as following:

1）  BM device operations

2）  BM context operations

3）  BM kernel operations

4）  BM memory operations

5）  BM networks operations

BM device operations include enumerating device, opening device, querying it, configuring it and closing it.

BM context operations include context creation, context binding and context destruction.

BM kernel operations include kernel creating and kernel destruction.

BM memory operations include device memory allocation, host memory allocation, device memory freeing, host memory freeing and memory copying between host memory and device memory.

BM networks operations include registering neural networks, inferencing networks as input and cleaning up networks.

**BMKernel**

The main, if not only, labor BMKernel engages in is formatting users’ computation requests into hardware instructions, thus freeing them from bothering about the exact byte or bit loca- tions each computation parameter values should be fitted into. A typical workflow begins by users configuring a BMKernel context. And then they specify their computation requests by calling computation APIs. Finally they acquire the generated hardware instructions. The in- structions may be sent to be executed on real hardware, or be processed for further analysis and transformations, all on users’ tastes.

**BMContext**

BMContext describes BM resource context, generated by bm_init(), and released by bm_exit(). Applications should call bm_init() first, and call bm_exit() before exit. Example as follow:

```
int main(int argc, char *argv[]) {
  bmctx_t ctx;   // BM context handle
  bmerr_t ret;
  ret = bm_init (0, &ctx);  // init resource, and get context

  ......

  bm_exit (ctx);  // release resources
  return 0;
}

```

**BMMemory**

There are three types of memory: host memory/device memory/local memory.

1)     **host memory** :  also called system memory, this type memory used in host, and can use **malloc()/free()** or **new/delete** to alloc and free memory. This memory used by applications.

2)     **device memory** : also called global memoy, this type memory used in device such as BM1682/BM1880 device. BMMemory manage this type memory to store neural networks data.

3)      **local memory** :  also called chip memory, only accessed by chip.

Normally, original data stored in host memory, need to be transferred to device memory by **bm_memcpy_s2d()**. TPU chip can only access local memory, so there are some kernel constructions such as **tl_load()**/**tl_store()** to transfer data between device memory and local memory.

Data transfer as follows:

![img](https://developer-assets.sophon.cn/sophon-developer-prod/editor/19/05/07/20/5cd177d25135d.jpg)



BMMemory provides APIs to manage Device Memory. The main APIs as follows:

| **API**                    | **Description**                                              |
| -------------------------- | ------------------------------------------------------------ |
| **bmmem_device_alloc_raw** | Alloc the device memory by specified size, and return the device memory handle. |
| **bmmem_device_free**      | Free device memory                                           |
| **bmmem_device_size**      | Get the memory size pointed to by the device memory handle   |
| **bmmem_device_addr**      | Get the address of the memory through the device memory handle; the address can be used in BMKernel APIs. |
| **bm_memcpy_s2d**          | Copy data from system memory to device memory                |
| **bm_memcpy_d2s**          | Copy data from device memory to system memory                |

**BMNet inference engine**

BMNet inference engine is neural network inference engine, uses **bmodel** to build environment, and infer input data to get result data (output data).

**bmodel** is a deep neural network model format for BITMAIN TPU processors, which contains the weight of a specific neural network, instruction streams of different shapes, and so on. It is generated by BMNet using caffemodel. For example, using resnet caffemodel to generate resnet.bmodel. One bmodel file can support multiple shapes (N/C/H/W). So before do inference, **bmnet_set_input_shape()** should be called to tell which shape to do inference.

The main APIs as follows:

| **API**                   | **Description**                                              |
| ------------------------- | ------------------------------------------------------------ |
| **bmnet_register_bmodel** | use bmodel to register BMNet environment，and generate BMNet context handle. |
| **bmnet_set_input_shape** | set input shape(NCHW), this shape must support by registered bmodel. |
| **bmnet_get_output_info** | get output info，such as output data size and output shape, and so on. |
| **bmnet_inference**       | infer input data, and get output data.                       |
| **bmnet_cleanup**         | exit BMNet environment, and release resources.               |

### BMNet Architecture

**General Description**

![img](https://developer-assets.sophon.cn/sophon-developer-prod/editor/19/05/07/20/5cd1783fceabb.jpg)

The BMNet contains two types of tools, calibration_caffe and bm_builder.bin for caffe model, and calibration_onnx, bm_builder_onnx.bin for onnx model. The tool “calibration_caffe” takes a caffemodel file and training data to convert a new INT8 caffemodel file and an calibration table file.These two files are the input of BMNET,and make INT8 computation on BM1880 is possible. The bm_builder.bin combines frontend, optimizer and backend modules into one executable binary, and links to libbmnet.so. It takes network’s caffemodel and deploy.prototxt as inputs, and finally generates bmodel after compiled.

More detailed information about bmnet toolkit, please visit the [BMNet Compiler page](https://sophon-edge.gitbook.io/project/~/edit/drafts/-LU_30IkmOdXvIuO5Sl_/toolkit/bmnet-compi







## Installation

### Get BMNNSDK

You can freely downloaded the BMNNSDK installation package at BitMian website <https://sophon.cn/drive/35.html> or：

```
$ git clone https://github.com/BM1880-BIRD/bm1880-bmnnsdk-usb.git

```

BM1880 supports three types of run mode, they are USB mode, Cmodel and SoC mode, and we provide compression package, installation package and docker image for each of them.

- Compression package: you can unzip and install manually, making it easy to debug and install.
- Installation package: one-click installation, regardness of installation details.
- Docker image：you can use it directly without changing the host environment.(only for usb mode)

You can choose one that suits your need and download.

- USB Compression package：bmtap2-bm1880-usb_x.y.z.tar.gz

**Contents**

BMNNSDK installation package contains driver, runtime library, header, tools and example codes.

```
BMNNSDK
   |-- bin          // related tools
   |-- documents    // related documents
   |-- include      // runtime library headerfile, for secondary development
   |-- lib          // runtime library, for runtime and secondary development
   |-- driver       // device driver
   |-- test         // test program
   |-- example      // example code
   |-- python       // Python api
|-- install.sh
|-- uninstall.sh

```

### BMNNSDK installation

We support three types of runtime mode for 1880, they are Cmodel, USB and SoC mode, we will describe how to install and test the SDK for each mode as follow.

#### USB Mode

In USB mode, BMNNSDK is installed on the X86 host, and calling chip’s computing for deep learning, the environment requirement are as follows.

- Hardware environment: X86 host with usb, BM1880 Neural Network Stick.
- Operating system: Ubuntu/CentOS.
- Package: dkms、libgoogle-glog-dev、libboost-all-dev、libprotobuf-dev, libusb.
- Ubuntu 16.04 is recommended, you can execute below commands to install package.

```
$ sudo apt-get install dkms libgoogle-glog-dev libboost-all-dev libprotobuf-dev

```

Please execute below commands to install package on CentOS（>=7.2）host.

**Compression package**

Compression package include installation script, please copy the compression package to x86, unzip and execute the script install.sh.

```
$ tar zxvf bmtap2-bm1880-usb-x.y.z.tar.gz
$ cd bmtap2-bm1880-usb-x.y.z
$ sudo ./install.sh

```

The script will install the BMNNSDK to default directory: /opt/bmtap2, and Symbolic Link will be created in the system content, it also will automatically compile and load the BM1880’s USB device by DKMS, which will drive the bmdnn.ko:

```
// you will see the installation folder in the/opt/bmtap2 after successful installation
$ ls /opt/bmtap2

// symbolic link will be found in /usr/bin、/usr/lib、/usr/include
$ ls -alh /usr/bin/bm*
$ ls –alh /usr/lib/bm*  
$ ls –alh /usr/include/bmtap2

// use lsmod to find driver information
$ lsmod | grep bmdnn
bmdnn

// if the host has BM1880 NNS，you will find device fold in the directory/dev
$ ls /dev/bm*
/dev/bm180-dev0

```

To uninstall the BMNNSDK ,simply execute the uninstall script in the installation directory.

```
$ sudo /opt/bmtap2/bm1880-usb-x.y.z/uninstall.sh

```

**Installation package**

Installation package is a self-extracting file that can be run directly. Please copy the installation package to x86 host and run it.

```
$ chmod +x bmtap2-bm1880-usb_x.y.z.run
$ sudo ./bmtap2-bm1880-usb -x.y.z.run

```

The installation package will install the BMNNSDK to default directory: /opt/bmtap2, and Symbolic Link will be created in the system content, it also will automatically compile and load the BM1880’s USB device by DKMS, which will drive the bmdnn.ko:

```
// you will see the installation folder in the directory /opt/bmtap2 after successful installation
$ ls /opt/bmtap2

// symbolic link will be found in /usr/bin、/usr/lib、/usr/include
$ ls -alh /usr/bin/bm*
$ ls –alh /usr/lib/bm*  
$ ls –alh /usr/include/bmtap2

// use lsmod to find driver information
$ lsmod | grep bmdnn
bmdnn

// if the host has BM1880 NNS, you will find the device file in the /dev directory

$ ls /dev/bm*
/dev/bm1880-dev0

```

To uninstall the BMNNSDK ,simply execute the uninstall script in the installation directory.

```
$ sudo /opt/bmtap2/bm1880- pcie-x.y.z/uninstall.sh

```

#### SoC Mode

In SoC mode, BMNNSDK is installed on the BM1880 Developer Board, use the compluting resources on the BM1880 SoC board to accelerate the deep learning calculation, the environment requirements are as follows.

- Hardware environment：BM1880 SoC board
- Operating system：BM1880 Linux Release

**Compression package**

Compression package contains the installation script, please copy it to the SoC board, unzip and execute the script install.sh in the directory.

```
$ tar zxvf bmtap2-bm1880-SoC-x.y.z.tar.gz
$ cd bmtap2-bm1880-SoC-x.y.z
$ sudo ./install.sh

```

The script will install the BMNNSDK to default directory: /opt/bmtap2, and Symbolic Link will be created in the system content, it also will load the BM1880’s TPU driver by insmod, which will drive the bmdnn.ko:

```
// you will see the installation folder in the/opt/bmtap2 after successful installation

$ ls /opt/bmtap2

// symbolic link will be found in /usr/bin、/usr/lib、/usr/include
$ ls -alh /usr/bin/bm*
$ ls –alh /usr/lib/bm*  
$ ls –alh /usr/include/bmtap2

// use lsmod to find driver information
$ lsmod | grep bmnpu
bmnpu

// you will find device file in the /dev directory
$ ls /dev/bm*
/dev/bm-npu

```

To uninstall the BMNNSDK ,simply execute the uninstall script in the installation directory.

```
$ sudo /opt/bmtap2/bm1880-SoC-x.y.z/uninstall.sh

```

**Installation package**

Installation package is a self-extracting file that can be run directly. Please copy the installation package to BM1880 SoC board and run it.

```
$ chmod +x bmtap2-bm1880-SoC_x.y.z.run
$ sudo ./bmtap2-bm1880-SoC-x.y.z.run

```

The installation package will install the BMNNSDK to default directory: /opt/bmtap2, and Symbolic Link will be created in the system directory, it also will load the BM1880’s TPU device by insmod, which will drive the bmdnn.ko:

```
// you will see the installation folder in the directory /opt/bmtap2 after successful installation
$ ls /opt/bmtap2

// symbolic link will be found in /usr/bin、/usr/bin、/usr/include

$ ls -alh /usr/bin/bm*
$ ls –alh /usr/lib/bm*  
$ ls –alh /usr/include/bmtap2

// use lsmod to find driver information
$ lsmod | grep bmnpu
bmnpu

// you will find the device file in the /dev directory
$ ls /dev/bm*
/dev/bm-npu

```

To uninstall the BMNNSDK ,simply execute the uninstall script in the installation directory.

```
$ sudo /opt/bmtap2/bm1880- SoC-x.y.z/uninstall.sh

```

#### CModel

In CModel, BMNNSDK use the host’s CPU for deeplearning compulting, you can use the BMNNSDK or develop the BMNNSDK application without BM1880 device. And the environment requirements are as follows:

- Hardware：X86 host
- Operating：Ubuntu/CentOS
- Software package：libgoogle-glog-dev、libboost-all-dev、libprotobuf-dev

```
$ sudo apt-get install libgoogle-glog-dev libboost-all-dev libprotobuf-dev

```

**Compression package**

Compression package contains the installation script, please copy it to the x86 host, unzip and execute the script install.sh in the directory.

```
$ tar zxvf bmtap2-bm1880-cmodel-x.y.z.tar.gz
$ cd bmtap2-bm1880- cmodel-x.y.z
$ sudo ./install.sh

```

The script will install the BMNNSDK to default directory: /opt/bmtap2, and Symbolic Link will be created in the system content.

```
// you will see the installation folder in the/opt/bmtap2 after successful installation

$ ls /opt/bmtap2

// symbolic link will be found in /usr/bin、/usr/lib、/usr/include
$ ls -alh /usr/bin/bm*
$ ls –alh /usr/lib/bm*  
$ ls –alh /usr/include/bmtap2

```

To uninstall the BMNNSDK ,simply execute the uninstall script in the installation directory.

```
$ sudo /opt/bmtap2/bm1880-cmodel-x.y.z/uninstall.sh

```

**Installation package**

Installation package is a self-extracting file that can be run directly. Please copy the installation package to x86 host and run it.

```
$ chmod +x bmtap2-bm1880-cmodel_x.y.z.run
$ sudo ./bmtap2-bm1880- cmodel -x.y.z.run

```

The installation package will install the BMNNSDK to default directory: /opt/bmtap2, and Symbolic Link will be created in the system directory.

```
// you will see the installation folder in the directory /opt/bmtap2 after successful installation
$ ls /opt/bmtap2

// symbolic link will be found in /usr/bin、/usr/bin、/usr/include
$ ls -alh /usr/bin/bm*
$ ls –alh /usr/lib/bm*  
$ ls –alh /usr/include/bmtap2

```

To uninstall the BMNNSDK ,simply execute the uninstall script in the installation directory.

```
$ sudo /opt/bmtap2/bm1880- cmodel-x.y.z/uninstall.sh

```



## Function Testing

### Basic function testing

The Basic function testing use the network model(minist) and data include in the installation package for Neural Network inference, the test results will be output to the out subdirectory of the current directory, please make sure that the user has the write rights to the current directory.

```
$ source /opt/bmtap2/bm1880-<Mode>-x.y.z /test/test_bmnet.sh
$ mkdir out
$ run_test_bmnet_bm1880

```

Test test results are as follow：

```
$ run_test_bmnet_bm1880
begin to test net:mnist mnist <4,1,28,28>,epsilon:0.00001
<CMD>test_bmnet_bmodel /opt/bmtap2/bm1880-pcie_1.0.1/test/mnist/mnist_input_4_1_28_28.bin /opt/bmtap2/bm1880-pcie_1.0.1/test/mnist/mnist_4_1_28_28.bmodel out//mnist_output.bin 4 1 28 28 0.00001
input size:12544
WARRING:Logging before InitgoogleLogging()is written to STDERR

```

```
# run_test_bmnet_bm1880 
begin to test net: mtcnn det1 <1,3,12,12>
<CMD> test_bmnet_bmodel /opt/bmtap2/bm1880-usb_1.0.1/test/../models/mtcnn/det1_input_1_3_12_12.bin /opt/bmtap2/bm1880-usb_1.0.1/test/../models/mtcnn/det1_1_3_12_12.bmodel out//det1_output.bin 1 3 12 12 
input size: 432
WARNING: Logging before InitGoogleLogging() is written to STDERR
I1026 19:41:03.865362  2635 bm_firmware.cpp:76] check firmware status ...
I1026 19:41:03.865628  2635 bm_firmware.cpp:82] firmware loading ...
I1026 19:41:03.929674  2635 bm_firmware.cpp:47] firmware load success
I1026 19:41:08.937716  2635 bm_firmware.cpp:98] firmware is running
I1026 19:41:08.937757  2635 bm_device.cpp:104] device[0] opened,gmem_size : 0x40000000
output size:6
outputs[0]: [1,4,1,1], "conv4-2"
outputs[1]: [1,2,1,1], "conv4-1"
test_bmnet_bmodel: load 107 us, run 106 us, read 76 us
('/opt/bmtap2/bm1880-usb_1.0.1/test/../models/mtcnn/det1_output_1_3_12_12_ref.bin', ' vs. ', 'out//det1_output.bin')
Result matched @ epsilon = 0.000000
 det1<1,3,12,12> passed
begin to test net: mobilenet mobilenet <1,3,224,224>
<CMD> test_bmnet_bmodel /opt/bmtap2/bm1880-usb_1.0.1/test/../models/mobilenet/mobilenet_input_1_3_224_224.bin /opt/bmtap2/bm1880-usb_1.0.1/test/../models/mobilenet/mobilenet_1_3_224_224.bmodel out//mobilenet_output.bin 1 3 224 224 
input size: 150528
WARNING: Logging before InitGoogleLogging() is written to STDERR
I1026 19:41:09.092887  2662 bm_firmware.cpp:76] check firmware status ...
I1026 19:41:09.093133  2662 bm_firmware.cpp:85] firmware is running
I1026 19:41:09.093152  2662 bm_device.cpp:104] device[0] opened,gmem_size : 0x40000000
output size:1000
outputs[0]: [1,1000,1,1], "fc7"
test_bmnet_bmodel: load 3773 us, run 2820 us, read 222 us
('/opt/bmtap2/bm1880-usb_1.0.1/test/../models/mobilenet/mobilenet_output_1_3_224_224_ref.bin', ' vs. ', 'out//mobilenet_output.bin')
Result matched @ epsilon = 0.000000
 mobilenet<1,3,224,224> passed
test_bmnet_bm1880 success

```

### Python API testing

BMNNSDK provide Python Wrapper，and you can use the python interface for deeplearning application development：

```
// bmnet inference test
$ python /opt/bmtap2/bm1880-<MODE>_x.y.z/python/test/test_mobilenet.py

```

The testing results are as follows:

```
# python /opt/bmtap2/bm1880-usb_1.0.1/python/test/test_mobilenet.py 
WARNING: Logging before InitGoogleLogging() is written to STDERR
I1103 11:35:07.977723 21141 bm_firmware.cpp:76] check firmware status ...
I1103 11:35:07.977876 21141 bm_firmware.cpp:85] firmware is running
I1103 11:35:07.977897 21141 bm_device.cpp:104] device[0] opened,gmem_size : 0x40000000
input size 150528
output size 1000


```







## Programming with BMNNSDK

There are two ways to program with runtime library:

- BMNet
- BMKernel.

### Programming by BMNet

We provide multiple utility tools to convert CAFFE models into machine instructions. These instructions, as well as model’s weights, would be packed into a file named bmodel (model file for BITMAIN targets), which can be executed in BITMAIN board directly. BMNet has implemented many common layers, the full list of build-in layers is in below table, and many more layers are in developing:

|            |              |        |             |           |
| ---------- | ------------ | ------ | ----------- | --------- |
| Activation | BatchNorm    | Concat | Convolution | Eltwise   |
| Flatten    | InnerProduct | Join   | LRN         | Normalize |
| Permute    | Pooling      | PReLU  | PriorBox    | Reorg     |
| Reshape    | Scale        | Split  | Upsample    |           |

Programming flow as follow :

BMNet takes CAFFE framework generated caffemodel and deploy file deploy.prototxt as input. After processing in stages such as front end, optimizer and back end, bmodel file can be generated.

```
$ bm_builder.bin \
   –t bm1880 \
   -n googlenet \
   -c /data/bmnet_models/googlenet/googlenet.caffemodel \
   -m /data/bmnet_models/googlenet/googlenet_deploy.prototxt \
   --enable-layer-group=yes \
   -s 1,3,224,224 \
   -o bmnet/out/googlenet_1_3_224_224.bmodel

```

If layers of your network model are all supported in BMNet, it is very convenient to use command line to compile the network, otherwise you can refer to BMKernel model.

### Programming by BMKernel

If programming by kernel, then call bmruntime_bmkernel_create() function to create a BMkernel. After BMkernel is created, applications can use BMkernel interfaces to generate kernel commands, and then submit the commands by bmruntime_bmkernel_submit(). At last, bmruntime_bmkernel_destroy() should be called to release the kernel resources. Programming flow chart as follow :

![img](https://developer-assets.sophon.cn/sophon-developer-prod/editor/19/05/07/20/5cd17a91d09aa.jpg)

​														Programming flow chart

BMNET provides a serials API to add customized layers without modifying the BMNet core code. Customized layer could be a pure new layer or could be instead of original caffe layer in bmnet. Below tutorial will guide through the steps to create a simple custom layer (use LeakyRelu layer as an example, source code could be found in bmnet/example/customized_layer_1880/) instead of original caffe layer in BMNet.

**Add new caffe layer definition**

Modify the bmnet_caffe.proto in path “bmnet/examples/customized_layer_1880/proto”. Firstly, you need to check whether the layer exist or not. If it exists skip this step, if it doesn’t exist please append a new line at the end of LayerParameter with a new index and add definition of LayerParameter. 

- ***Note: new layer must be added at the end line, for example, add a ReLUParameter.***

```
message LayerParameter {
optional string name = 1; // the layer name
optional string type = 2; // the layer type
repeated string bottom = 3; // the name of each bottom blob
repeated string top = 4; // the name of each top blob
...
optional AccuracyParameter accuracy_param = 102;
optional EmbedParameter embed_param = 137;
optional ExpParameter exp_param = 111;
optional ReLUParameter relu_param = 123; 
}

```

```
// Message that stores parameters used by ReLU Layer 
message ReLUParameter {
optional float negative_slope = 1 [default = 0];
enum Engine { 
   DEFAULT = 0; 
   CAFFE = 1;
   CUDNN = 2;
  }
  optional Engine engine = 2 [default = DEFAULT]; 
}

```

**Add new CAFFE layer class**

Create a child class that inherited from CustomizedCaffeLayer, and implement layer_name(), dump(), codegen() member methods :

- layer_name(): needs to return the string name of layer type. 
- setup(): option. Only support to set set_sub_type if necessay. if not implement set_sub_type = layer type. 
- dump(): dump the parameter’s details of new added CAFFE layer in this function. 
- codegen(): convert parameters of CAFFE layer to tg_customized_param, which is param- eter of customized IR.

```
#include <bmnet/frontend/caffe/CaffeFrontendContext.hpp> #include <bmnet/frontend/caffe/CustomizedCaffeLayer.hpp>
class LeakyReluLayer: 
public CustomizedCaffeLayer { 
  public:LeakyReluLayer () : CustomizedCaffeLayer() {} // return type name of new added CAFFE layer. std::string layer_name() {
  return std::string("ReLU"); 
}

// dump parameters of CAFFE layer object layer_.
  void dump () {
  const caffe::ReLUParameter &in_param = layer_.relu_param(); float negative_slope = in_param. negative_slope(); std::cout << "negative_slope:" << negative_slope;
}
void setup(TensorOp* op) {
  CustomizedCaffeLayer::setup(op);
  TGCustomizedParameter* param = op->mutable_tg_customized_param(); 
  param->set_sub_type("leakyrelu");

// convert parameters of CAFFE layer to customized // IR(TensorOp *op)'s parameter(tg_customized_param)
 void codegen(TensorOp *op) {
 // get input shape
 const TensorShape & input_shape = op->input_shape(0);
 
 // get parameter from caffe proto
 const caffe:: ReLUParameter&in_param = layer_.relu_param();
 float negative_slope = in_param.negative_slope();
 
 // set normal output shape
 TensorShape *output_shape = op->add_output_shape();
 output_shape ->CopyFrom(input_shape);
 
 // set out_param
 TGCustomizedParameter* out_param = op->
      mutable_tg_customized_param(); 
 out_param ->add_f32_param(negative_slope);
 }
};

```

**Add new Tensor Instruction class**

Create a child class that inherited from CustomizedTensorFixedInst, a class to convert IR to instructions, and implement inst_name(), dump(), encode() member functions:

- *inst_name(): needs to return IR name, lowercase with prefix “tg*” + sub*type, sub_type is set at 6.2.* 
- *dump(): dump tg_customized_param’s details of IR op*. 
- encode(): convert IR to instructions. If the IR could be deployed to NPU, 

please use BMKernel api to implement it, or you can just implement a pure CPU version used c++ language.

```
#include <bmnet/targets/plat-bm188x/BM188xBackendContext.hpp>
#include <bmnet/targets/plat-bm188x/CustomizedTensorFixedInst.hpp>
#include <bmkernel/bm_kernel.h>
namespace bmnet {
class TGLeakyReluFixedInst: public CustomizedTensorFixedInst { public:
   TGLeakyReluFixedInst() : CustomizedTensorFixedInst() {} 
   ~ TGLeakyReluFixedInst () {}
   // return type name of IR
   std::string inst_name() {
     return std::string("tg_leakyrelu");
   }
   // dump tg_customized_param of IR op_.
   void dump () {
     const TGCustomizedParameter& param = op_.tg_customized_param(); 
	float alpha = param.f32_param(0);
     std::cout << "alpha:" << alpha << std::endl;
   }
   //extract parameters of tg_customized_param ,
   // and implement instructions. 
   void encode();
 private:
     void forward(
        gaddr_t bottom_gaddr , gaddr_t top_gaddr , 
		int input_n , int input_c ,
		int input_h , int input_w);
}；
}


```

#### NPU Version

If the IR could be deployed to NPU, please use BMKernel APIs to implement the function encode(). More details about BMKernel APIs, please refer to related document

```
void TGLeakyReluFixedInst::encode() {
  const TGCustomizedParameter& param = op_.tg_customized_param(); 
  const TensorShape& input_shape = op_.input_shape(0);
  float negative_slope = param.f32_param(0); 
  assert(negative_slope > 0);
  gaddr_t input_data_gaddr      = op_.global_input(0) +
     get_global_neuron_base();
  gaddr_t output_data_gaddr     = op_.global_output(0) +
     get_global_neuron_base();
  forward ( 
       input_data_gaddr , 
	  output_data_gaddr , 
	  input_shape.dim(0), 
	  input_shape.dim(1), 
	  input_shape.dim(2), 
	  input_shape.dim(3));
} 
void TGLeakyReluFixedInst::forward(
    gaddr_t     bottom_gaddr,
	gaddr_t.    top_gaddr,
	int         input_n ,
	int         input_c ,
	int         input_h , 
	int         input_w)
{
  gaddr_t slice_bottom_gaddr    = bottom_gaddr
  gaddr_t slice_top_gaddr       = top_gaddr
  int count                     = input_n * input_c * input_h *input_w;
  int slice_num                 = get_slice_num_element_wise(*_ctx,3, count + 1);

  int gt_right_shift_width = m_calibrationParameter.relu_param().
     gt_right_shift_width();
  int le_right_shift_width = m_calibrationParameter.relu_param().
     le_right_shift_width();
  int gt_scale = m_calibrationParameter.relu_param().gt_scale();
  int le_scale = m_calibrationParameter.relu_param().le_scale();

  for (int slice_idx = 0; slice_idx < slice_num; slice_idx++) { int count_sec = count / slice_num + (slice_idx < count % slice_num);
      // set shape
      shape_t input_shape = shape_t1(count_sec);
      tensor_lmem *bottom = _ctx->tl_alloc(input_shape, FMT_I8,CTRL_AL);
      tensor_lmem *relu = _ctx->tl_alloc(input_shape, FMT_I8,CTRL_AL);
      tensor_lmem *neg = _ctx->tl_alloc(input_shape, FMT_I8,CTRL_AL); 
	  // load
      _ctx->gdma_load(bottom, slice_bottom_gaddr, CTRL_NEURON); bmk1880_relu_param_t p13;
      p13.ofmap = relu;
      p13.ifmap = bottom;
      _ctx->tpu_relu(&p13); 
	  bmk1880_mul_const_param_t p; 
	  p.res_high = NULL;
	  p.res_low = relu;
	  p.a = relu;
      p.b = gt_scale;
      p.b_is_signed = true;
      p.rshift_width = gt_right_shift_width;
      _ctx->tpu_mul_const(&p);
      bmk1880_min_const_param_t p1;
      p1.min = neg;
      p1.a = bottom;
      p1.b = 0;
      p1.b_is_signed = 1;
      _ctx->tpu_min_const(&p1);
      p.res_high = NULL;
      p.res_low = neg;
      p.a = neg;
      p.b = le_scale;
      p.b_is_signed = true;
      p.rshift_width = le_right_shift_width;
      _ctx->tpu_mul_const(&p);
      bmk1880_or_int8_param_t p2;
      p2.res = bottom;
      p2.a = relu;
      p2.b = neg;
      _ctx->tpu_or_int8(&p2);
      //move result to global
      _ctx->gdma_store(bottom, slice_top_gaddr, CTRL_NEURON);
      //free
      _ctx->tl_free(neg);
      _ctx->tl_free(relu);
      _ctx->tl_free(bottom);
      slice_bottom_gaddr += count_sec * INT8_SIZE;
      slice_top_gaddr += count_sec * INT8_SIZE;
   }
}

```

#### CPU Version

If the IR could only be converted using CPU, please add a new cpu op, and store IR op_ to it:

```
void TGLeakyReluFixedInst::encode() {
  op_.add_threshold_x(m_inputCalibrationParameter[0].blob_param(0).threshold_y());
  op_.add_threshold_y(m_calibrationParameter.blob_param(0).threshold_y());
  add_cpu_op(_ctx->bm_get_bmk(),"LeakyReluOp", op_); 
}

```

Navigate to the cpu_op folder, and create a new cpp source file, the name of which should be same as type name of customized layer. In the file, you need to create a child class that inherited from CpuOp, and implement run() member method with c++ code. Finally, please register the new class with REGISTER_CPU_OP().

```
#include <bmnet/targets/cpu/cpu_op.hpp>

namespace bmnet {

class LeakyReluOp: public CpuOp {
public:
void run() {
     assert(op_.type() == "ELU");
	const TensorShape& input_shape = op_.input_shape(0);
	int count = GetTensorCount(input_shape);
	char *input_data = NULL;
	char *output_data = NULL;
	float *bottom_data = NULL;
	float *top_data = NULL;
	if (op_.threshold_x_size() > 0) {
	  input_data = reinterpret_cast <char*>(op_.global_input(0)); 
	  bottom_data = (float*)malloc(sizeof(float) * count); 
	  for(inti=0;i<count;++i){
	  bottom_data[i] = input_data[i] * op_.threshold_x(0) /128.0; }
       }
	}
     else {
	  bottom_data = reinterpret_cast <float*>(op_.global_input(0));
	}
	if (op_.threshold_y_size() > 0) {
       output_data = reinterpret_cast <char*>(op_.global_output(0)); 
	  top_data = (float*)malloc(sizeof(float) * count);
	}
	else {
	  top_data = reinterpret_cast <float*>(op_.global_output(0));
	}
	  float negative_slope = op_.tg_customized_param().f32_param(0); 
	  for (int i = 0; i < count; ++i) {
   top_data[i] = std::max(bottom_data[i], (float)0)
       + negative_slope * (std::min(bottom_data[i], (float)0));
}
for(inti=0;i<count;++i){
   if (op_.threshold_y_size() > 0) {
      int fixed_data = (int)(top_data[i] * 128 / op_.threshold_y (0) + 0.5);
      output_data[i] = (fixed_data < -128) ? -128 : ((fixed_data > 127) ? 127 : fixed_data);
    }
}
if (op_.threshold_y_size() > 0) {
   free(top_data);
   }
if (op_.threshold_x_size() > 0) {
   free(bottom_data);
   }
  }
};
}//namespace of bmnet.
// register CPU OP LeakyReluOp
REGISTER_CPU_OP(LeakyReluOp); 

```

In order to compile the new added source file, please add it the CMakeLists.txt in the same folder.

### Programming application

**Introduction to development environment**

We provide a docker development image for users, it includes tools and dependent libraries that required for BMNNSDK application development, and users can use it to develop the BMNNSDK application. 



BMNNSDK Docker development image: bmtap2-dev_latest.docker（Note: the docker development image in this section is different from the docker deployment image in the previous chapter.） 

Docker development image does not contain the BMNNSDK, please import the BMNNSDK to Docker development image for development before you use it.

**Use the development environment**

Please make sure you have installed the BMNNSDK before you use the docker development environment, and then import it to the docker development environment.

**The example for compiling the usb mode**

```
$ tar xvf bmtap2-bm1880-usb-x.y.z.tar.gz
$ cd bmtap2-bm1880-usb -x.y.z
$ docker run -v $PWD:/workspace/ -e LOCAL_USER_ID=`id -u` -it bmtap2-dev:lates

```

Afer entering the docker container, the example for compiling usb mode(the command executed in the container, please use user@workspace$)



```
// example for compiling bmnet inference
user@:/workspace$ cd examples/bmnet_inference
user@:/workspace$ make -f Makefile.pcie

// example for compling tensor scalaer
user@:/workspace$ cd examples/tensor_scalar
user@:/workspace$ make -f Makefile. pcie

```

**The example for compiling SoC mode**

Unzip the BMNNSDK compression package of SoC mode, import it to the docker development image, and run the docker development image.

```
$ tar xvf bmtap2-bm1682-SoC-x.y.z.tar.gz
$ cd bmtap2-bm1682-SoC-x.y.z
$ docker run -v $PWD:/workspace/ -e LOCAL_USER_ID=`id -u` -it bmtap2-dev:latest

```

Afer entering the docker container, the example for compiling SoC mode.

```
// the example for compiling bmnet inference
user@:/workspace$ cd examples/bmnet_inference
user@:/workspace$ make -f Makefile.SoC
// the example for compiling tensor scalaer
user@:/workspace$ cd examples/tensor_scalar
user@:/workspace$ make -f Makefile. SoC

```

**Running the sample code**

Code will be generated in the local directory:

```
user@:/workspace$ exit
$ ls examples/bmnet_inferecne/bmnet_inference
$ ls examples/tensor_scalar/tensor_scalar

```

Deploy the code to the deployment environment, and run it. For USB mode, you can deploy it to a PC installed with the BM1880 development board. For SoC mode, you can deploy it to the BM1880 SoC development board via SD card, Ethernet, or packaged file system.

**Running**

The API of BMNet inference engine are needed for programming. Programming flow chart as follow :

![img](https://developer-assets.sophon.cn/sophon-developer-prod/editor/19/05/07/20/5cd17b24db035.jpg)

Programming flow chart

Example code as follows:

```
  bmctx_t ctx;
  bm_init(0, &ctx);
  
  bmnet_t net;
  bmnet_output_info_t output_info;
  bmnet_register_bmodel(ctx, bmodel, &net); // bmodel = “test.bmodel”
  bmnet_set_input_shape(net, input_shape);
  
  bmnet_get_output_info(net, &output_info);
  size_t output_size = output_info.output_size;
  uint8_t *output = new uint8_t[output_size];
  if (output == NULL) {
    fprintf(stderr, "output memory alloc failed.\n");
    exit(-1);
  }
  bmnet_inference(net, input, output);

  f_output.write((char *)output, output_size);
  f_output.close();

  delete[] output;
  delete[] input;

  bmnet_cleanup(net);
  bm_exit(ctx);


```



------

<div STYLE="page-break-after: always;"></div>



# FRAMEWORKS



## Caffe

### Network Configuration

### TensorOp

TensorOp represents a BMNET IR, which is a bridge between front end and back end. it provides lots of member method to set information to or get from it. Below is the prototype:

```
namespace bmnet { 
class TensorOp {
public:
  int input_shape_size();
  int output_shape_size();
  const TensorShape& input_shape(int index);
  const TensorShape& output_shape(int index);
  TensorShape* add_output_shape();
  u64 global_input(int index);
  u64 global_output(int index);
  TGCustomizedParameter* mutable_tg_customized_param(); 
  const TGCustomizedParameter& tg_customized_param();
};
}

```

**TensorOp::input_shape_size**

```
void TensorOp::input_shape_size()

```

Return the number of inputs.

**TensorOp::output_shape_size**

```
void TensorOp::output_shape_size()

```

Return the number of outputs.

**TensorOp::input_shape**

```
const TensorShape& TensorOp::input_shape( int index)

```

Return shape of input by index.

| Parameter | Type | Description                                    |
| --------- | ---- | ---------------------------------------------- |
| index     | int  | [Required] index of input that to be returned. |

**TensorOp::output_shape**

```
const TensorShape& TensorOp::output_shape(int index)

```

Return shape of output by index. 

| Parameter | Type | Description                                     |
| --------- | ---- | ----------------------------------------------- |
| index     | int  | [Required] index of output that to be returned. |

**TensorOp::add_output_shape**

```
TensorShape* TensorOp::add_output_shape()

```

Return a mutable pointer to a new added TensorShape of outputs. The returned TensorShape could be modified latter.

**TensorOp::global_input**

```
u64 TensorOp::global_input(int index) 

```

Return offset of input tensor by index, while it was stored in device memory.

| Parameter | Type | Description                                    |
| --------- | ---- | ---------------------------------------------- |
| index     | int  | [Required] index of input that to be returned. |

**TensorOp::global_output**

```
u64 TensorOp::global_output(int index) 

```

Return offset of output tensor by index, while it was stored in device memory.

| Parameter | Type | Description                                     |
| --------- | ---- | ----------------------------------------------- |
| index     | int  | [Required] index of output that to be returned. |

**TensorOp::mutable_tg_customized_param**

```
TGCustomizedParameter* TensorOp::mutable_tg_customized_param() 

```

Return a mutable pointer to parameters of customized BMNET IR.

**TensorOp::tg_customized_param**

```
const TGCustomizedParameter& TensorOp::tg_customized_param() 

```

Return reference of customized BMNET IR’s paramters.



### CustomizedCaffeLaye

CustomizedCaffeLayer is abstract class, which is used to implement a Layer to convert CAFFE Layer into BMNet IR(please refer to Chapter 5 for details about BMNet IR). If you want to introduce a customized CAFFE layer into BMNet, please inherit this class and implement all pure virtual functions of it. The CustomizedCaffeLayer inherits from CaffeLayer/Layer class. Below are the prototypes of them:

```
namespace bmnet {
class Layer {
 public:
   Layer();
   virtual  ~Layer(void);
   virtual  std::string layer_name() = 0;
   virtual  void dump () = 0;
   virtual  void codegen(TensorOp *op) = 0;

protected:
   void add_output_offset(int offset);
};
} 

namespace bmnet {

class CaffeLayer : public Layer { 
public:
   CaffeLayer(){}
   virtual ~CaffeLayer(void); 
protected:
   caffe::LayerParameter &layer_; 
};
} 

namespace bmnet {

class CustomizedCaffeLayer : public CaffeLayer { 
public:
   CustomizedCaffeLayer(); 
   ~CustomizedCaffeLayer();
   void setup(TensorOp* op) override {
 ... 
 ...
     TGCustomizedParameter* param = op->mutable_tg_customized_param ();
     param->set_sub_type(layer_name()); 
    }
};
}

```

**CustomizedCaffeLayer::layer_name**

```
std::string CustomizedCaffelayer::layer_name() 

```

Pure virtual function, return type of new added CAFFE layer.

**CustomizedCaffeLayer::dump**

```
Pure virtual function, is used to print information of CAFFE Layer.

```

**CustomizedCaffeLayer:: setup**

```
void CustomizedCaffelayer::setup() 

```

Option. It is used to set sub type of Customized Layer only. Implement by default. If child class will override it, this parent class setup function must be call first.

**CustomizedCaffeLayer::codegen**

Pure virtual function, is used to setup BMNET IR according to LayerParameter of CAFFE Layer. In this function, you should setup output shape and fill parameters to TensorOp.

```
TBD

```

| Parameter | Type      | Description                                  |
| --------- | --------- | -------------------------------------------- |
| op        | TensorOp* | [Required] pointer to a instance of BMNET IR |

**CustomizedCaffeLayer::add_output_offset**

```
void CustomizedCaffelayer::add_output_offset (int offset)

```

Protected member method, should be called when setup output offset of Layer’s top.

| Parameter | Type | Description                               |
| --------- | ---- | ----------------------------------------- |
| offset    | int  | [Required] offset of output, should be 0. |

**CustomizedCaffeLayer::layer_**

```
caffe::LayerParameter CustomizedCaffelayer::&layer_ 

```

Protected member variable, which is reference of customized CAFFE layer’s LayerParameter.

### CustomizedTensorFixedInst

CustomizedTensorFixedInst is abstract class, which is used to implement a Layer to convert BMNET IR into instructions by BMKernel APIs. Please inherit this class and implement all pure virtual functions of it. The CustomizedTensorFixedInst inherits from TensorFixedInst/ TensorInst class. Below are the prototypes of them:

```
namespace bmnet {
class TensorFixedInst: public TensorInst { 
public:
  TensorFixedInst() : TensorInst() {} 
  TensorFixedInst(TensorOp &op) : TensorInst(op) {} 
  virtual ~ TensorFixedInst (void);
  void SetCalibrationParameter(
     const LayerCalibrationParameter &calibration_parameter) { 
	m_calibrationParameter = calibration_parameter;
}
  void AddInputCalibrationParameter(
     const LayerCalibrationParameter &calibration_parameter){  
	m_inputCalibrationParameter.push_back(calibration_parameter);
} 
protected:
  LayerCalibrationParameter m_calibrationParameter; 
  std::vector <LayerCalibrationParameter >
     m_inputCalibrationParameter;
};
}

namespace bmnet {
class TensorInst {
public:
  TensorInst();
  virtual ~TensorInst(void);
  virtual std::string inst_name() = 0;
  virtual void dump () = 0;
  virtual void encode () = 0;

protected:
  TensorOp &op_; 
};
}

namespace bmnet {

class CustomizedTensorFixedInst : public TensorFixedInst { 
public:
  CustomizedTensorFixedInst ();
  ~CustomizedTensorFixedInst (); 
protected:
  u64 get_global_neuron_base();
  u64 get_global_weight_base();
}; 
}


```

**CustomizedTensorFixedInst::inst_name**

```
std::string CustomizedTensorFixedInst::inst_name() 

```

Pure virtual function, return type of customized BMNET IR.

**CustomizedTensorFixedInst::dump**

```
void CustomizedTensorFixedInst::dump() 

```

Pure virtual function, is used to print information of BMNET IR.

**CustomizedTensorFixedInst::encode**

```
void CustomizedTensorFixedInst::encode()

```

Pure virtual function, is used to convert BMNET IR into instructions using BMKernel APIs.

**CustomizedTensorFixedInst::get_global_neuron_base**

```
u64 CustomizedTensorFixedInst::get_global_neuron_base() 

```

Protected member method, return the base address, where the neurons are stored in device memory.

**CustomizedTensorFixedInst::get_global_weight_base**

```
u64 CustomizedTensorFixedInst::get_global_weight_base() 

```

Protected member method, return the base address, where weight is stored in device memory.

**CustomizedTensorFixedInst::op_**

```
TensorOp CustomizedTensorFixedInst::&op_ 

```

Protected member variable, which is reference of BMNET IR.

### TGCustomizedParamter

TGCustomizedParamter represents a customized BMNET IR’s parameters. It provides member methods to set parameters to or get from it. Below is the prototype:

```c++
namespace bmnet {
    
class TGCustomizedParameter {
public:
  int i32_param_size();
  int f32_param_size();
  int i32_param(int index);
  float f32_param(int index);
  void add_i32_param(int value);
  void add_f32_param(float value);
};
}

```

**TGCustomizedParamter::i32_param_size**

```
void TGCustomizedParamter::i32_param_size() 

```

Return the number of int parameters, which stored in TGCustomizedParamter.

**TGCustomizedParamter::f32_param_size**

```
void TGCustomizedParamter::f32_param_size() 

```

Return the number of float parameters, which stored in TGCustomizedParamter.

**TGCustomizeParamter::i32_param**

```
int TGCustomizedParamter::i32_param(int index) 

```

Return int parameter by index.

| Parameter | Type  | Description                                            |
| --------- | ----- | ------------------------------------------------------ |
| index     | index | [Required] index of int parameter that to be returned. |

**TGCustomizeParamter::f32_param**

```
float TGCustomizedParamter::f32_param( int index) 	

```

Return int parameter by index.

| Parameter | Type  | Description                                              |
| --------- | ----- | -------------------------------------------------------- |
| index     | index | [Required] index of float parameter that to be returned. |

**TGCustomizeParamter::add_i32_param**

```
void TGCustomizedParamter::add_i32_param(int value)

```

Append a new int parameter to TGCustomizedParamter.

| Parameter | Type | Description                |
| --------- | ---- | -------------------------- |
| value     | int  | [Required]  int parameter. |

**TGCustomizeParamter::add_f32_param**

```
void TGCustomizedParamter::add_f32_param(int value)

```

Append a new int parameter to TGCustomizedParamter.

| Parameter | Type  | Description                  |
| --------- | ----- | ---------------------------- |
| value     | float | [Required]  float parameter. |

### TensorShape

TensorShape represents a shape of tensor. Below is the prototype:

```c++
namespace bmnet {

class TensorShape { 
public:
  void CopyFrom(const TensorShape& from); 
  int dim_size() const;
  int dim(int index);
  void add_dim(int value);
};
}

```

**TensorShape::dim_size**

```
int TensorShape::dim_size()

```

Return the number of dims.

**TensorShape::dim**

```
int TensorShape::dim(int index) 

```

Return one dim by index.

| Parameter | Type | Description                                   |
| --------- | ---- | --------------------------------------------- |
| Index     | int  | [Required]  index of dim that to be returned. |

**TensorShape::add_dim**

```
void TensorShape::add_dim(int value)

```

Append a dim to TensorShape.

| Parameter | Type | Description                         |
| --------- | ---- | ----------------------------------- |
| value     | int  | [Required]  new dim to be appended. |

**TensorShape::CopyFrom**

```
void TensorShape::CopyFrom(const TensorShape& from)

```

Copy from another TensorShape instance.

| Parameter | Type               | Description                              |
| --------- | ------------------ | ---------------------------------------- |
| value     | const TensorShape& | [Required]  source TensorShape instance. |

### CaffeBuilder

CaffeBuilder is a class, which provides a uniform interface to combine front end/optimizer/back end core code into one, to compile CAFFE neuron network graph into bmodel file. The CaffeBuilder inherits from Builder class, which is a base compiler class. Below are the prototypes of them:

```c++
namespace bmnet { 
    
class Builder {
public:
  Builder(CHIP_VER ver);
  virtual ~Builder();
  void addCustomizedTensorInst(TensorInst *inst);
  void build(int n, int c, int h, int w, int opt);
  void store_prototxt(const char *dst);
  void store_model(const char *net_name, const char *dst);
};
}

```

```c++
namespace bmnet { 

class CaffeBuilder : public Builder { 
public:
  CaffeBuilder(CHIP_VER ver, const char *modified_proto , const char *caffemodel , const char *weight_bin , const char *in_ctable , const char *out_ctable);
  ~CaffeBuilder();
  void addCustomizedLayer(Layer *layer);
};

```

**CaffeBuilder::CaffeBuilder**

```
CaffeBuilder::CaffeBuilder(
CHIP_VER ver ,
const char *modified_proto ,
const char *caffemodel ,
const char *weight_bin ,
const char *in_ctable ,
const char *out_ctable)

```

Constructor function of CaffeBuilder class.

| Parameter      | Type        | Description                                                  |
| -------------- | ----------- | ------------------------------------------------------------ |
| ver            | CHIP_VER    | [Required]  The target chip version. Currently only BM_CHIP_BM1880 isavailable. |
| modified_proto | const char* | [Optional] The modified prototxt file, please refer Chapter 4 to get more detail. |
| caffemodel     | const char* | [Required] The specified caffemode file of network           |
| weight_bin     | const char* | [Optional] The specified weight file of network              |
| in_ctable      | const char* | [Required] The specified calibration table file of network   |
| out_ctable     | const char* | [Required] The specified weight file of network              |

 modified_proto are optional parameters, that means you no need to fill all of this parameters. Below combination are valid: 1) caffemodel only; 2) caffemodel, as well as modified_protos

**CaffeBuilder::Builder**

Core member function of CaffeBuilder class, used to compile the network by specifying input shape and optimization level.

| Parameter | Type | Description                 |
| --------- | ---- | --------------------------- |
| n,c,h,w   | int  | [Required]  The input shape |

| opt       | int  | [Optional] The input optimization options. The default value is BM_OPT_LAYER_GROUP_WITH_WEIG |

Below are the values for opt.

| value                        | Description                                                  |
| ---------------------------- | ------------------------------------------------------------ |
| OPT_NONE                     | No optimization                                              |
| BM_OPT_LAYER_GROUP           | Divides layers into clusters to optimize the bandwidth overhead. |
| BM_OPT_LAYER_GROUP_WITH_WEIG | Add additional optimization to reduce the device memory footprint and reshape weight. |

**CaffeBuilder::store_prototxt**

store the optimized network graph as a file.

| Parameter | Type        | Description                   |
| --------- | ----------- | ----------------------------- |
| dst       | const char* | [Required]  File to be stored |

**CaffeBuilder::store_model**

```
void CaffeBuilder::store_model(
const char* net_name ,
const char* dst,
onst char* plugin_path=nullptr)

```

Store compiled instructions, weight and other information of the network as a bmodel file.

| Parameter   | Type        | Description                       |
| ----------- | ----------- | --------------------------------- |
| net_name    | const char* | [Required]  the network name.     |
| dst         | const char* | [Required]  File to store bmodel. |
| Plugin_path | const char* | [Required]  cpu op plugins.       |

**CaffeBuilder::addCustomizedLayer**

```
void CaffeBuilder::addCustomizedLayer( Layer* layer)

```

Register a new added customized layer, which used to convert CAFFE layer into BMNet IR (Intermediate representation).

| Parameter | Type   | Description                                    |
| --------- | ------ | ---------------------------------------------- |
| Layer     | Layer* | [Required]  pointer to instance of Class Layer |

**CaffeBuilder::addCustomizedTensorInst**

```
void CaffeBuilder::addCustomizedTensorInst(TensorInst* inst)

```

Register a new added customized TensorInst (Tensor Instruction), which used to convert BMNet IR into instructions.

| Parameter | Type        | Description                                    |
| --------- | ----------- | ---------------------------------------------- |
| inst      | TensorInst* | [Required]  pointer to instance of Class Layer |





------

<div STYLE="page-break-after: always;"></div>







# TOOLKIT

## BMNet Compiler

### Introduction

The BMNET library is designed to convert the neural networks defined by CAFFE to target instructions. It seems like a compiler which translates high-level language into machine instruc- tions. It also contains three phase which are the front end, the optimizer and the back end. The front end parses source code, extracts network prototxt and weights. The optimizer is responsible for doing a broad variety of transformations to try to improve the code’s running time. The back end (also known as the code generator) then maps the code onto the target instruction set. In the BM1880 platform,we add a new feature called INT8 computation,it can provide better performance such as inference speedup. INT8 computation need an calibration table to modify network parameter,you can refer section 2 for how to generate a network’s calibration table. Refer this document,you can convert a network from FP32 to INT8 without significant accuracy loss.

### General Description

We provide multiple utility tools to convert CAFFE models into machine instructions. These instructions, as well as model’s weights, would be packed into a file named bmodel (model file for BITMAIN targets), which can be executed in BITMAIN board directly. BMNet has implemented many common layers, the full list of build-in layers is in below table, and many more layers are in developing:

| Activation | BatchNorm    | Concat | Convolution | Eltwise   |
| ---------- | ------------ | ------ | ----------- | --------- |
| Flatten    | InnerProduct | Join   | LRN         | Normalize |
| Permute    | Pooling      | PReLU  | PriorBox    | Reorg     |
| Reshape    | Scale        | Split  | Upsample    |           |

If layers of your network model are all supported in BMNet, it is very convenient to use command line to compile the network, otherwise you can refer to Chapter 3 to add customized layers.

**Programing model**

The BMNET library offers a set of API and tool to convert caffemodel into machine instructions, which is saved in bmodel file. The bmodel file also keeps more information of network model, such as network name, target name, shape, weight, etc.



### Calibration Caffe Tool Guide

**Introduction**

● The tool would use caffe as inference framework and collect required statistics. 

● Given a caffe prototxt and fp32 caffemodel can automatically generate both calibration table which contain calibration info and int8 caffemodel.

**Support network list**

resnet18|resnet50|alexnet_winograd|unet|custom_model|alexnet|yolov3|yolov2|mobilenet|vgg16|googlenet|resnet50_winograd|lenet|det1|densenet|det2|resnet101|SSD_300x300|det3|googlenet_v3_winograd|googlenet_v3|resnet152|mobilenet_v2  

**Get calibration caffe toolkit**

You can download the toolkit from:

```
$ wget https://sophon-file.bitmain.com.cn/sophon-prod/drive/19/02/09/16/BM1880-Calibration-Tools.zip

```

and the files included in this toolkit as below, the CustomModel and the Resnet50 offered just for examples.

```
calibration-caffe-tools
├── BMNet_1880_api.pdf
├── build
│   └── calibration_math.so
├── calibration_caffe.bin
├── Calibration Tool Guide.pdf
├── CustomModel
│   ├── custom.caffemodel
│   ├── custom.prototxt
│   ├── input.txt
│   ├── test2.jpg
│   └── test.jpg
├── custom_model.json
└── Resnet50
    ├── deploy.prototxt
    ├── ILSVRC2012_val
    │   └── input.txt
    ├── resnet50_input_1_3_224_224.bin
    └── ResNet-50-model.caffemodel


```

**Usage**

- Put the prototxt and fp32 caffemodel in the directory of output_path.

- The calibration table and int8 caffemodel would generate in the

  ouput_path, the script as following:

```
$ ./calibration_caffe.bin [net_name] [output_path] --iteration [iteration batch size]

```

- The relative parameter is as following:

  ○ [net_name]: net name ○ [output_path]: output path of prototxt and int8 caffemodel. ○ [iteration batch size]: calibration batch size.

**Input data layer**

- You can define the calibration data in the caffe prototxt. You can see

  example in the deploy.prototxt.

- The relative parameter is as following:

  - [data_list]: The file describes where to find the images. Each line is the path to image.

  - [h]: input data height

  - [w]: input data width

  - [color_format]: Specify which color format you want to use. Only

    support RGB/BGR.

  - [r/g/b_mean]: RGB mean value. If > 0, all image will subtract the

    mean value.

  - [scale]: The scale value of the data. It will multiply to the data after minus the r/g/b mean value. The default value is 1

  - [mirror]: Specify the data needs to mirror or not. The default value is 0.

    - 0: no need to mirror
    - 1: vertical and horizontal
    - 2: vertical
    - 3: horizontal

  - [transpose]: Specify the data transpose axises. The default is [2,0,1] (equal to [c,h,w] order).

  - [padding]: If true, padding is added when resize to the target size to keep the original aspect ratio.The default is false.

  - [debug]: Save each data as specific format in “debug” folder in the working directory. Note that it is saved before doing transpose. The default is None.

    - npy: Save as numpy array
    - image: Save as image

**Custom model support**

If you want to calibrate your own model, you can define ‘custom_model.json’. The relative parameter is as following:

- [name]: net name
- [in_prototxt]: input caffe prototxt file
- [in_caffemodel]: input caffe model

The out file will be ‘bmnet_your_net_name_calibration_table.pb2’ and ‘bmnet_your_net_name_int8.caffemodel’

**Example**

Enter calibration_tool folder while you get the toolkit from

```bash
$ wget https://sophon-file.bitmain.com.cn/sophon-prod/drive/19/02/09/16/BM1880-Calibration-Tools.zip

```

```
Resnet50/
├── deploy.prototxt
├── ILSVRC2012_val  //ImageNet dataset，you can download from www.image-net-org
└── ResNet-50-model.caffemodel

```

You can download the dataset ILSVRC2012_val here:   <http://www.image-net.org/challenges/LSVRC/2012/nnoupb/ILSVRC2012_img_val.tar>

Describe your jpeg dataset path in deploy.prototxt

```protobuf
name: "ResNet-50"
input_dim: 1
input_dim: 3
input_dim: 224
input_dim: 224

layer {
  name: 'input'
  type: 'Python'
  top: 'data'
  python_param {
    module: 'custom_data_layer.general_data_layer'
    layer: 'DataLayer'
    param_str: "{'data_list': ./Resnet50/ILSVRC2012_val/input.txt, 'color_format': rgb, 'h': 224, 'w': 224, 'r_mean': 123.68, 'g_mean': 116.779, 'b_mean': 103.939}"
  }
}
...
...

```

Calibration toolkit also support lmdb dataset, describe your lmdb-dataset path in deploy.prototxt

```protobuf
layer {
        name: "data"
        type: "Data"
        top: "data"
        top: "label"
        include {
                phase: TEST
        }
        transform_param {
                mirror: false
                crop_size: 224
        }
        data_param {
                source: "/path/to/imagenet/ilsvrc12_val_lmdb"
                batch_size: 1
                backend: LMDB
        }
}

```

and the input.txt describe the path of jpeg files, content as below:

```
./Resnet50/ILSVRC2012_val/ILSVRC2012_val_00000001.JPEG
./Resnet50/ILSVRC2012_val/ILSVRC2012_val_00000002.JPEG
./Resnet50/ILSVRC2012_val/ILSVRC2012_val_00000003.JPEG
./Resnet50/ILSVRC2012_val/ILSVRC2012_val_00000004.JPEG
./Resnet50/ILSVRC2012_val/ILSVRC2012_val_00000005.JPEG
./Resnet50/ILSVRC2012_val/ILSVRC2012_val_00000006.JPEG
./Resnet50/ILSVRC2012_val/ILSVRC2012_val_00000007.JPEG
./Resnet50/ILSVRC2012_val/ILSVRC2012_val_00000008.JPEG
./Resnet50/ILSVRC2012_val/ILSVRC2012_val_00000009.JPEG
./Resnet50/ILSVRC2012_val/ILSVRC2012_val_00000010.JPEG
...

```

Now, you can start the Resnet50 caffemodel calibration

```
$ ./calibration_caffe.bin resnet50 ./resnet50 --iteration 100
WARNING: Logging before InitGoogleLogging() is written to STDERR
W1229 09:45:44.144830 12707 _caffe.cpp:139] DEPRECATION WARNING - deprecated use of Python interface
W1229 09:45:44.144860 12707 _caffe.cpp:140] Use this instead (with the named "weights" parameter):
W1229 09:45:44.144862 12707 _caffe.cpp:142] Net('Resnet50/deploy.prototxt', 1, weights='Resnet50/ResNet-50-model.caffemodel')
I1229 09:45:44.147876 12707 layer_factory.hpp:77] Creating layer input
I1229 09:45:44.153451 12707 net.cpp:220] Creating Layer input
I1229 09:45:44.153475 12707 net.cpp:516] input -> data
I1229 09:45:44.154451 12707 net.cpp:258] Setting up input
I1229 09:45:44.154466 12707 net.cpp:265] Top shape: 1 3 224 224 (150528)
I1229 09:45:44.154469 12707 net.cpp:273] Memory required for data: 602112
I1229 09:45:44.154474 12707 layer_factory.hpp:77] Creating layer conv1
I1229 09:45:44.154484 12707 net.cpp:220] Creating Layer conv1
I1229 09:45:44.154486 12707 net.cpp:542] conv1 <- data
I1229 09:45:44.154491 12707 net.cpp:516] conv1 -> conv1
I1229 09:45:44.154544 12707 net.cpp:258] Setting up conv1
I1229 09:45:44.154551 12707 net.cpp:265] Top shape: 1 64 112 112 (802816)
I1229 09:45:44.154556 12707 net.cpp:273] Memory required for data: 3813376
I1229 09:45:44.154564 12707 layer_factory.hpp:77] Creating layer bn_conv1
I1229 09:45:44.154572 12707 net.cpp:220] Creating Layer bn_conv1
I1229 09:45:44.154575 12707 net.cpp:542] bn_conv1 <- conv1
I1229 09:45:44.154580 12707 net.cpp:503] bn_conv1 -> conv1 (in-place)
I1229 09:45:44.154624 12707 net.cpp:258] Setting up bn_conv1
I1229 09:45:44.154630 12707 net.cpp:265] Top shape: 1 64 112 112 (802816)
I1229 09:45:44.154633 12707 net.cpp:273] Memory required for data: 7024640
I1229 09:45:44.154642 12707 layer_factory.hpp:77] Creating layer scale_conv1
I1229 09:45:44.154649 12707 net.cpp:220] Creating Layer scale_conv1
I1229 09:45:44.154652 12707 net.cpp:542] scale_conv1 <- conv1
I1229 09:45:44.154656 12707 net.cpp:503] scale_conv1 -> conv1 (in-place)
I1229 09:45:44.154667 12707 scale_layer.cpp:52] num_axes=1
I1229 09:45:44.154672 12707 layer_factory.hpp:77] Creating layer scale_conv1
...
...
...
res5b 23.8178100586 0
res5c 32.5854530334 0
bn2a_branch1 9.26634883881 4
res2c_relu 10.6714229584 0
res4e 15.3665313721 0
res5a_relu 27.6742744446 0
bn5b_branch2c 8.03337287903 6
res4d_branch2a 7.00451898575 8
bn4f_branch2b 10.0731954575 5
bn2b_branch2a 7.84093761444 6
bn2b_branch2b 7.20697212219 6
bn2b_branch2c 10.2082700729 6
res5a_branch2c 1.2891266346 5
res5a_branch1 5.15547370911 6
res5a_branch2a 7.32843542099 7
res3d_branch2b 6.73829030991 7
res3d_branch2c 2.87677979469 6
res3d_branch2a 9.06925201416 7
res3d_branch2b_relu 10.6139621735 0
res2a_relu 15.9442462921 0
bn4e_branch2b 6.69408226013 6
scale5a_branch2a 9.30217647552 6
scale5a_branch2c 12.7850370407 6
scale5a_branch2b 9.97138404846 7
Time: 146.367562s


```

- In the path of Resnet50/, you can see bmnet_resnet50_ calibration_table.1x10.pb2 and bmnet_resnet50_int8.1x10.caffemodel.

```
Resnet50/
├── bmnet_resnet50_calibration_table.1x10
├── bmnet_resnet50_calibration_table.1x10.pb2
├── bmnet_resnet50_calibration_table.1x10.prototxt
├── bmnet_resnet50_int8.1x10.caffemodel
├── deploy.prototxt
├── ILSVRC2012_val
└── ResNet-50-model.caffemodel

```



### bm_builder.bin

**Description**

The bm_builder.bin combines frontend, optimizer and backend modules into one executable binary, and links to libbmnet.so. It takes network’s caffemodel and deploy.prototxt as inputs, and finally generates bmodel after compiled.

Get the bm_builder toolkit：

you need install the BMNNSDK usb mode on your ubuntu x86-64 host，[how to install BMNSDK usb mode](https://sophon-edge.gitbook.io/project/~/drafts/-LUmqi_IKRAPPLVBDJSI/primary/overview/neural-network-stick#step-2-install-the-bmnnsdk).

bm_builder.bin in path:

```
/opt/bmtap2/bm1880-usb_1.0.3.1/bin$ ll
-rwxr-xr-x  1 root root   60472 12月 26 11:14 bm_builder.bin*

```

**End-user Options**

```
bm_builder.bin 
    -t or --target 
        Specify the name of BITMAIN target board (bm1880).
    -n or --name 
        Specify the name of deep learning network.
    -s or --shape 
        Specify the input shape of network. Dims should be separated by commas and no backspace is
allowed.
    -u or --plugin 
        Specify the directories of cpu op plugins.
    -c or --caffemodel 
        Specify the caffemodel generated by calibration_caffe.bin.
    -m or --modified_proto
 
        If you want to modify the prototxt, specify the modified deploy.prototxt of network.
    -o or --out_model 
        Specify the output bmodel file.
    -d or --in_ctable=input_ctable_file 

        Specify the calibration table generated by calibration_caffe.bin.
    -e or --out_ctable=output_ctable_file 
        Specify the output of optimizer calibration table.
    -p or --out_proto=output_prototxt_file 
        Specify the optimizer prototxt file of network.
    --enable -weight -optimize=yes|no [no]
        Specify the option(yes or no) to enable or disable optimization .
       

```

**Example**

```
$ cd calibation_tool/Resnet50
/opt/bmtap2/bm1880-usb_1.0.3.1/bin/bm_builder.bin 
    -t bm1880 
    -n resnet50 
    -c bmnet_resnet50_int8.1x10.caffemodel 
    --in_ctable=bmnet_resnet50_calibration_table.1x10.pb2 
    --out_ctable=bmnet_resnet50_calibration_opt_table.1x10.pb2 
    --enable-weight-optimize=yes 
    --enable-layer-group=yes 
    --fc-left-shift=6 
    -s 1,3,224,224 
    -p resnet50_frontend_opt.proto 
    -o resnet50.bmodel

```



- ***please pay attention that parameter bm_builder.bin used above should be one line***

  

resnet50.bmodel can be generated.

```
Resnet50/
├── bmnet_resnet50_calibration_opt_table.1x10.pb2
├── bmnet_resnet50_calibration_table.1x10
├── bmnet_resnet50_calibration_table.1x10.pb2
├── bmnet_resnet50_calibration_table.1x10.prototxt
├── bmnet_resnet50_int8.1x10.caffemodel
├── bmnet.s
├── deploy.prototxt
├── ILSVRC2012_val
├── resnet50.bmodel
├── resnet50_frontend_opt.proto
├── resnet50_input_1_3_224_224.bin
└── ResNet-50-model.caffemodel

```

**bmodel testing**

How to test the bmodel you can follow the instructions below If you use the Edge Development Board SoC mode,

```
on ubuntu x86-64 host pc:
git clone https://github.com/BM1880-BIRD/bm1880-ai-demo-program.git
//copy the bmtap2-bm1880-soc_basic_test folder to rootfs of BM1880 EDB，such as /system/
//copy resnet50.bmodel,resnet50_input_16_3_224_224.bin to rootfs of BM1880 EDB，such as /system/

on BM1880 shell:
cd /system/data
./load_driver.sh
ldconfig
cd /system/bmtap2-bm1880-soc_basic_test/bin/
./test_bmnet_bmodel resnet50_input_1_                                                     
3_224_224.bin resnet50.bmodel ouput.bin 1 3 224 224                                                                                  
<CMD> ./test_bmnet_bmodel resnet50_input_1_3_224_224.bin resnet50.bmodel ouput.bin 1 3 224 224                                       
Runtime Version : [1.0.3]                                                                                                            
input size: 150528                                                                                                                   
output size:1000                                                                                                                     
outputs[0]: [1,1,1,1000], "fc1000"                                                                                                   
test_bmnet_bmodel: load 112 us, run 15216 us, read 11 us                                                                             
WARNING: Logging before InitGoogleLogging() is written to STDERR                                                                     
I0101 08:02:39.781909   238 bm_device_soc.cpp:216] device[0] closed 

```

For NNS or  usb mode of Edge Development Board, you can follow the instruction below:

```
$ /opt/bmtap2/bm1880-usb_1.0.3.1/bin/test_bmnet_bmodel resnet50_input_1_3_224_224.bin resnet50.bmodel ouput.bin 1 3 224 224
<CMD> /opt/bmtap2/bm1880-usb_1.0.3.1/bin/test_bmnet_bmodel res/resnet50_input_1_3_224_224.bin r50_batch_1.bmodel output.bin 1 3 224 224 
Runtime Version : [1.0.3]
input size: 150528
WARNING: Logging before InitGoogleLogging() is written to STDERR
I0114 21:07:43.254546 15189 bm_firmware.cpp:76] check firmware status ...
I0114 21:07:43.255086 15189 bm_firmware.cpp:82] firmware loading ...
I0114 21:07:43.361970 15189 bm_firmware.cpp:47] firmware load success
I0114 21:07:49.373096 15189 bm_firmware.cpp:98] firmware is running
I0114 21:07:49.373186 15189 bm_device.cpp:104] device[0] opened,gmem_size : 0x40000000
output size:4000
outputs[0]: [1,1,1,1000], "prob_1"
 [Softmax run]: count: 1000 axis: 1 channels: 1000 outer_num: 1 inner_num: 1 threshold_x: 28.1843 threshold_y: 128
cpu_op: softmax_op done
test_bmnet_bmodel: load 116 us, run 15200 us, read 13 us  


```



### Calibration ONNX Tool Guide

**Description**

Calibration tool for onnx model. 

**Get calibration ONNX tool**

You can download the toolkit from:

<https://sophon-file.bitmain.com.cn/sophon-prod/drive/19/00/21/11/BM1880_Calibration_Tools.zip>

and the files included in this toolkit as below, the CustomModel and the Resnet50 offered just for examples.

```
calibration_onnx_tool/
├── bin
│   ├── bm_builder_onnx.bin
│   ├── onnx_calibration.bin
│   ├── run_resnet50_bmodel_armv8
│   └── run_resnet50_bmodel_x86
├── lib
│   ├── armv8
│   ├── libbmkernel.so
│   ├── libbmnet_caffe_pb.so
│   ├── libbmnet.so
│   ├── libbmodel.so
│   ├── libbmruntime.so
│   ├── libcaffe2.so
│   ├── libonnx_proto.so
│   ├── libonnx.so
│   └── x86_64
├── Readme.txt
├── res
│   ├── imagenet_classes.txt
│   ├── imagenet_partial
│   └── resnet50_input_1_3_224_224.bin
└── Resnet50
    ├── resnet50.onnx
    └── run_resnet50_bmodel.cpp


```

**Usage**

```
$ ./bin/onnx_calibration.bin 
parse arg ret: 0
Invalide arguments
  onnx_calibration 
  -d dataset path
  -m onnxmodel file
  -o output model file
  -i iteration number
  -b batch size

```

**Example**

```
$ cd calibration_onnx_tool
$ export LD_LIBRARY_PATH=./lib/
$ bin/onnx_calibration.bin 
          -m ./Resnet50/resnet50.onnx 
          -d ./res/imagenet_partial/LSVRC-2012/ 
          -o r50.cal.onnx 
          -i 10 
          -b 1

onnxmodel ./Resnet50/resnet50.onnx
dataset ./res/imagenet_partial/LSVRC-2012/
output model r50.cal.onnx
iteration 10
input batch size 1
parse arg ret: 0
<CMD> bin/onnx_calibration.bin -m ./Resnet50/resnet50.onnx -d ./res/imagenet_partial/LSVRC-2012/ -o r50.cal.onnx -i 10 -b 1 
This version of onnx-caffe2 targets ONNX operator set version 7, but the model we are trying to import uses version 8.  We will try to import it anyway, but if the model uses operators which had BC-breaking changes in the intervening versions, import will fail.
This version of onnx-caffe2 targets ONNX operator set version 7, but the model we are trying to import uses version 8.  We will try to import it anyway, but if the model uses operators which had BC-breaking changes in the intervening versions, import will fail.
This version of onnx-caffe2 targets ONNX operator set version 7, but the model we are trying to import uses version 8.  We will try to import it anyway, but if the model uses operators which had BC-breaking changes in the intervening versions, import will fail.
This version of onnx-caffe2 targets ONNX operator set version 7, but the model we are trying to import uses version 8.  We will try to import it anyway, but if the model uses operators which had BC-breaking changes in the intervening versions, import will fail.
This version of onnx-caffe2 targets ONNX operator set version 7, but the model we are trying to import uses version 8.  We will try to import it anyway, but if the model uses operators which had BC-breaking changes in the intervening versions, import will fail.
WARNING: Logging before InitGoogleLogging() is written to STDERR
W0115 11:41:41.498390 21843 init.h:99] Caffe2 GlobalInit should be run before any other API calls.
W0115 11:41:41.500347 21843 init.h:99] Caffe2 GlobalInit should be run before any other API calls.
I0115 11:41:41.803261 21843 Calibration_legacy.cpp:111] pInputDims NCHW: 1 3 224 224
I0115 11:41:41.803356 21843 Calibration_legacy.cpp:119] datum CHW: 3 256 256
I0115 11:41:41.804275 21843 Calibration_legacy.cpp:111] pInputDims NCHW: 1 3 224 224
I0115 11:41:41.804330 21843 Calibration_legacy.cpp:119] datum CHW: 3 256 256
I0115 11:41:41.805279 21843 Calibration_legacy.cpp:111] pInputDims NCHW: 1 3 224 224
I0115 11:41:41.805331 21843 Calibration_legacy.cpp:119] datum CHW: 3 256 256
I0115 11:41:41.806298 21843 Calibration_legacy.cpp:111] pInputDims NCHW: 1 3 224 224
I0115 11:41:41.806352 21843 Calibration_legacy.cpp:119] datum CHW: 3 256 256
I0115 11:41:41.807260 21843 Calibration_legacy.cpp:111] pInputDims NCHW: 1 3 224 224
I0115 11:41:41.807310 21843 Calibration_legacy.cpp:119] datum CHW: 3 256 256
I0115 11:41:41.808189 21843 Calibration_legacy.cpp:111] pInputDims NCHW: 1 3 224 224
I0115 11:41:41.808254 21843 Calibration_legacy.cpp:119] datum CHW: 3 256 256
I0115 11:41:41.809103 21843 Calibration_legacy.cpp:111] pInputDims NCHW: 1 3 224 224
I0115 11:41:41.809151 21843 Calibration_legacy.cpp:119] datum CHW: 3 256 256
I0115 11:41:41.809998 21843 Calibration_legacy.cpp:111] pInputDims NCHW: 1 3 224 224
I0115 11:41:41.810055 21843 Calibration_legacy.cpp:119] datum CHW: 3 256 256
I0115 11:41:41.810925 21843 Calibration_legacy.cpp:111] pInputDims NCHW: 1 3 224 224
I0115 11:41:41.810973 21843 Calibration_legacy.cpp:119] datum CHW: 3 256 256
I0115 11:41:41.811820 21843 Calibration_legacy.cpp:111] pInputDims NCHW: 1 3 224 224
I0115 11:41:41.811872 21843 Calibration_legacy.cpp:119] datum CHW: 3 256 256

...

layer {
  name: "res5c_1"
  blob_param {
    name: "res5c_1"
    threshold_y: 33.7025
  }
}
layer {
  name: "res5c_relu_1"
  blob_param {
    name: "res5c_relu_1"
    threshold_y: 33.7025
  }
}
layer {
  name: "pool5_1"
  blob_param {
    name: "pool5_1"
    threshold_y: 14.885545
  }
}
layer {
  name: "OC2_DUMMY_106"
  blob_param {
    name: "OC2_DUMMY_106"
    threshold_y: 14.885545
  }
  blob_param {
    name: "OC2_DUMMY_1"
    threshold_y: 0
  }
}
layer {
  name: "fc1000_1"
  blob_param {
    name: "fc1000_1"
    threshold_y: 28.184326
  }
}
layer {
  name: "prob_1"
  blob_param {
    name: "prob_1"
    threshold_y: 0.062530234
  }

```

You can see the the file r50.cal.onnx be generated.

```
./
├── bin
│   ├── bm_builder_onnx.bin
│   ├── onnx_calibration.bin
│   ├── run_resnet50_bmodel_armv8
│   └── run_resnet50_bmodel_x86
├── lib
│   ├── armv8
│   ├── libbmkernel.so
│   ├── libbmnet_caffe_pb.so
│   ├── libbmnet.so
│   ├── libbmodel.so
│   ├── libbmruntime.so
│   ├── libcaffe2.so
│   ├── libonnx_proto.so
│   ├── libonnx.so
│   └── x86_64
├── r50.cal.onnx
├── Readme.txt
├── res
│   ├── imagenet_classes.txt
│   ├── imagenet_partial
│   └── resnet50_input_1_3_224_224.bin
└── Resnet50
    ├── resnet50.onnx
    └── run_resnet50_bmodel.cpp


```



### bm_build_onnx.bin

**Description**

The bm_builder_onnx.bin combines frontend, optimizer and backend modulesinto one executable binary, and links to libbmnet.so. It takes network’scalibrated .onnx model as inputs, and finally generates bmodel after compiled.

**End-User Options**

```
bm_builder_onnx.bin [options]

    -enable-less-loss-fc          -enable less-loss FC
    -fc-left-shift=<int>          - FC left-shift for partial sum
    -force-less-loss-fc           - force less-loss FC
    
    -dump-all-neuron              -
    -dump-layer-group-info=<file> -Specify log location
    -enable-layer-group            -
        =yes                       -enable
        =no                        -disable
    -enable-softmax
        =yes                       -enable
        =no                        -disable
    -ignore-bank-conflict            -
    -layer-group-fix                - fix layer group for more pass
    -layer-group-sese                - use Single-Entry-Single-Exit tiling mode
    -name=<string>                -name of network
    -onnx=<file>                   -input onnx model
    -out-cmdbuf=<file>            -out cmdbuf file
    -out-model=<file>             -output bmodel file
    -out-proto=<file>             -output prototxt file
    -plugin=<string>              -path of cpu op plugin
    -quantized-onnx-model=<string> -the path for the quantized-onnx-model
    -shape=<string>               -n,c,h,w, give 0 mean using shape info in model, 
                                    example : -s 2, 0, 0, 0
    -target                        - Specify your target
        =bm1880                    - BM1880
        
    -help                          - Display available options (-help-hidden for more)
    -help-list                    - Display list of available options (-help-list-hidden for more)
    -version                       - Display the version of this program
    
    

```

**Example**

```
$ ./bin/bm_builder_onnx.bin -t bm1880 
                          -n r50 
                          -c r50.cal.onnx 
                          -s 1,0,0,0 
                          --enable-layer-group=yes 
                          -p r50_bmnet_opt_from_onnx.proto 
                          -o r50_batch_1.bmodel 
                          -u ./lib/
                          
<CMD> ./bin/bm_builder_onnx.bin -t bm1880 -n r50 -c r50.cal.onnx -s 1,0,0,0 --enable-layer-group=yes -p r50_bmnet_opt_from_onnx.proto -o r50_batch_1.bmodel -u ./lib/ 
target bm1880
W0115 13:52:28.163966 28228 OnnxFrontendContext.cpp:112] 
W0115 13:52:28.164011 28228 OnnxFrontendContext.cpp:113] OnnxFrontendContext: converting to bmnet model
W0115 13:52:30.412812 28228 BM188xBackendContext.cpp:114] 
W0115 13:52:30.412829 28228 BM188xBackendContext.cpp:115] BM188xBackendContext: building cmdbuf
W0115 13:52:30.420598 28228 conv_parallel_bmkernel.cpp:164] [ConvFixedParallel::split], coeff too large: 65536, not supported
W0115 13:52:30.420828 28228 conv_parallel_bmkernel.cpp:164] [ConvFixedParallel::split], coeff too large: 73728, not supported
W0115 13:52:30.421167 28228 conv_parallel_bmkernel.cpp:164] [ConvFixedParallel::split], coeff too large: 73728, not supported
W0115 13:52:30.421496 28228 conv_parallel_bmkernel.cpp:164] [ConvFixedParallel::split], coeff too large: 73728, not supported
frontend_out_ctable_file.pb2 fc1000_1
frontend_out_ctable_file.pb2 data_0


```

You can see the r50_batch_1.bmodel generated:

```
./
├── bin
│   ├── bm_builder_onnx.bin
│   ├── onnx_calibration.bin
│   ├── run_resnet50_bmodel_armv8
│   └── run_resnet50_bmodel_x86
├── bmnet.s
├── frontend_out_ctable_file.pb2
├── frontend_out_ctable_file.prototxt
├── lib
│   ├── armv8
│   ├── libbmkernel.so
│   ├── libbmnet_caffe_pb.so
│   ├── libbmnet.so
│   ├── libbmodel.so
│   ├── libbmruntime.so
│   ├── libcaffe2.so
│   ├── libonnx_proto.so
│   ├── libonnx.so
│   └── x86_64
├── optimizer_out_ctable_file.pb2
├── output.bin
├── r50_batch_1.bmodel
├── r50_bmnet_opt_from_onnx.proto
├── r50.cal.onnx
├── Readme.txt
├── res
│   ├── imagenet_classes.txt
│   ├── imagenet_partial
│   └── resnet50_input_1_3_224_224.bin
└── Resnet50
    ├── resnet50.onnx
    └── run_resnet50_bmodel.cpp

7 directories, 25 files


```

**bmodel testing**

The testing method is same as the method that  caffe bmodel used, you can visit the section above. 



------

<div STYLE="page-break-after: always;"></div>



# BMNNSDK APIS

## Headers

BMRuntime APIs are declared in three header files: 

1) “bmruntime.h” : this is a BMRuntime common header file, declares common BMRuntime definitions and APIs. This header file is also included by “bmruntime_bmnet.h” and “bmruntime_bmkernel.h” 

2) “bmruntime_bmnet.h” : this header file contains definitions and APIs used if programming by BMNet.

3) “bmruntime_bmkernel.h”: this header file contains definitions and APIs used if programming by BMKernel.





## Data Structure

### BM Runtime Library

**bmerr_t**

bmerr_t is a enum type which enumerates all API returned status. The values are listed as follows.

| Value                   | Description                                  |
| ----------------------- | -------------------------------------------- |
| BM_SUCCESS              | API call returns successfully                |
| BM_ERR_AGAIN            | API call fails due to device not ready       |
| BM_ERR_FAILURE          | API call returns general failure             |
| BM_ERR_TIMEOUT          | API call fails due to time out               |
| BM_ERR_UNINITIALIZED    | API call fails due to device un-initialized  |
| BM_ERR_INVALID_ARGUMENT | API call fails due to invalid argument       |
| BM_ERR_NOMEM            | API call fails due to insufficient memory    |
| BM_ERR_DATA             | API call fails due to data error             |
| BM_ERR_BUSY             | API call fails due to device being busy      |
| BM_ERR_NOT_SUPPORTED    | API call fails due to unsupported parameters |

**bmctx_t**

bmctx_t is a BM context handle, generated by bm_init(), released by bm_exit().

**bmdev_t**

bmdev_t is a BM device handle, generated by bm_device_open(), closed by bm_device_close().

**bm_devinfo_t**

bm_devinfo_t is a structure type which describes device info. It includes the following members:

| Value      | Description                                               |
| ---------- | --------------------------------------------------------- |
| chip       | A enum value describes chip version.                      |
| npu_num    | A uint32_t type value describes NPU number.               |
| eu_num     | A uint32_t type value describes EU number.                |
| lmem_size  | A uint32_t type value describes local memory size.        |
| lmem_banks | A uint32_t type value describes local memory bank number. |
| gmem_size  | A uint32_t type value describes global memory size.       |

**bmmem_t**

bmmem_t is a handle which points to BM memory structure. bmmem_device_t, bmmem_host_t and bmmem_system_t are all alias of bmmem_t.

Define as follow:

```c++
struct bm_memory;
typedef struct bm_memory *bmmem_t;
typedef bmmem_t bmmem_device_t;
typedef bmmem_t bmmem_host_t;

```

Normally, bmmem_device_t is device memory handle, generated by bmmem_device_alloc() function.bmmem_host_t is host memory handle, generated by bmmem_host_alloc().

**bmnet_info_t**

bmnet_info_t is a structure type which describes BM network’s input info. It includes the following members:

| Value         | Description                                                  |
| ------------- | ------------------------------------------------------------ |
| batch_size    | A uint32_t type value describes batch size.                  |
| weight        | A uint8_t pointer type value which points to the weight memory. |
| weight_size   | A size_t type value describes weight memory size.            |
| cmdbuf        | A uint8_t pointer type value which points to the command buffer. |
| cmdbuf_size   | A size_t type value describes command buffer size.           |
| neuron_size   | A size_t type value describes neuron memory size.            |
| input_size    | A size_t type value describes input memory size.             |
| output_offset | A uint64_t type value describes output neuron offset to neuron base. |
| output_size   | A size_t type value describes output neuron size in bytes.   |

Command buffer: command buffer stores instruction streams generated by BMNet using caffe model, and these instruction streams can be executed by TPU processor.

**bmnet_output_info_t**

bmnet_output_info_t is a structure type which describes BM network’s output info. It includes the following members:

| Value           | Description                                                  |
| --------------- | ------------------------------------------------------------ |
| output_size     | Total output size of inference.                              |
| output_num      | Output number.                                               |
| name_array      | Array of pointers to the output names                        |
| shape_array     | Array of pointers to the output shapes                       |
| threshold_array | Array of pointers to the output threshold（meaningless on BM1682） |

**bmnet_t**

bmnet_t is a BMNet context handle, generated by bmnet_register_bmodel(), released by bmnet_cleanup().







## BMNNSDK API v1

BMNNSDK provides a lightweight set of c/c++APIs for deep learning application developer, it consists of TPU BMRuntime Library, BMKernel Library and BMNet Library. Which will be described in detail in this section.

### BM Runtime Library

**bm_init**

```c++
bmerr_t  bm_init(
int        index,
bmctx_t   *ctx)

```

bm_init() initializes BM device and creates a handle to BM context.

| Parameter | Type   | Description                           |
| --------- | ------ | ------------------------------------- |
| index     | Input  | Not used now. Set 0 as default value. |
| ctx       | Output | The pointer of BM context handle.     |

**bm_exit**

```c++
void  bm_exit(
bmctx_t  ctx)c

```

bm_exit() must be called before application exits. It will release all internal resources.

| Parameter | Type  | Description                                          |
| --------- | ----- | ---------------------------------------------------- |
| ctx       | Input | The BM context handle which is created by bm_init(). |

**bm_enum_devices**

```c++
void  bm_enum_devices(
int            *count, 
bm_devinfo_t   devinfo[])

```

bm_enum_devices() enumerates all BM devices in the system.

| Parameter | Type   | Description               |
| --------- | ------ | ------------------------- |
| count     | Output | The count of BM device.   |
| devinfo   | Output | The array of device info. |

**bm_device_open**

```c++
bmerr_t  bm_device_open(
int         index,
bmdev_t    *dev)

```

bm_device_open() opens a BM device.

| Parameter | Type   | Description                      |
| --------- | ------ | -------------------------------- |
| index     | Input  | The index of BM device.          |
| dev       | Output | The pointer of BM device handle. |

**bm_device_close**

```c++
void    bm_device_close(
bmdev_t    dev)

```

bm_device_close() closes an opened BM device.

| Parameter | Type  | Description           |
| --------- | ----- | --------------------- |
| dev       | Input | The BM device handle. |

**bm_device_query**

```c++
bmerr_t    bm_device_query(
bmdev_t     dev, 
int          id, 
void        *buf)

```

bm_device_query() always returns BM_ERR_NOT_SUPPORTED now.

**bm_device_config**

```c++
bmerr_t    bm_device_config(
bmdev_t    dev, 
int         id, 
void        *buf)

```

bm_device_config() always returns BM_ERR_NOT_SUPPORTED now.

**bm_device_get_info**

```c++
bm_devinfo_t   bm_device_get_info(
bmdev_t   dev)

```

bm_device_get_info() return a BM device information.

| Parameter | Type  | Description           |
| --------- | ----- | --------------------- |
| dev       | Input | The BM device handle. |

**bm_context_create**

```c++
bmerr_t    bm_context_create(
bmctx_t     *ctx)

```

bm_context_create() creates a BM context.

| Parameter | Type   | Description                       |
| --------- | ------ | --------------------------------- |
| ctx       | Output | The pointer of BM context handle. |

**bm_context_destroy**

```c++
void   bm_context_destroy(
bmctx_t     ctx)

```

bm_context_destroy() destroys a BM context.

| Parameter | Type  | Description            |
| --------- | ----- | ---------------------- |
| ctx       | Input | The BM context handle. |

**bm_bind_device**

```c++
bmerr_t   bm_bind_device(
bmctx_t      ctx,
bmdev_t     dev)

```

bm_bind_device() binds a BM context with a BM device.

| Parameter | Type  | Description            |
| --------- | ----- | ---------------------- |
| ctx       | Input | The BM context handle. |
| dev       | Input | The BM device handle.  |

**bm_unbind_device**

```c++
void     bm_unbind_device(
bmctx_t      ctx)  

```

bm_unbind_device() unbinds a BM context with the BM device.

| Parameter | Type  | Description            |
| --------- | ----- | ---------------------- |
| ctx       | Input | The BM context handle. |

**bm_get_device**

```c++
bmdev_t    bm_get_device(
bmctx_t    ctx)

```

bm_get_device() returns the BM device handle which is bound with the BM context.

| Parameter | Type  | Description            |
| --------- | ----- | ---------------------- |
| ctx       | Input | The BM context handle. |

**bmruntime_bmkernel_create**

```c++
bmerr_t    bmruntime_bmkernel_create(
bmctx_t             ctx,
bmkernel_handle_t    **p_bk_ctx)

```

bmruntime_bmkernel_create() creates a BM kernel with the BM context. The p_bk_ctx points to a thread local variable, so you can use this API to create multi BM contexts in multiple threads, they are independent. But you can’t own more than one BM context at the same time in one thread, otherwise there will be a memory leak.

| Parameter | Type   | Description                      |
| --------- | ------ | -------------------------------- |
| ctx       | Input  | The BM context handle.           |
| p_bk_ctx  | Output | The pointer of BM kernel handle. |

**bmruntime_bmkernel_submit**

```c++
void   bmruntime_bmkernel_destroy(
bmctx_t     ctx)

```

bmruntime_bmkernel_submit() the BM kernel with the BM context.

| Parameter | Type  | Description            |
| --------- | ----- | ---------------------- |
| ctx       | Input | The BM context handle. |

**bmruntime_bmkernel_destroy**

```c++
void   bmruntime_bmkernel_destroy(
bmctx_t     ctx)

```

bmruntime_bmkernel_destroy() destroys the BM kernel with the BM context.

| Parameter | Type  | Description            |
| --------- | ----- | ---------------------- |
| ctx       | Input | The BM context handle. |

**bmmem_device_alloc_raw**

```c++
bmmem_device_t   bmmem_device_alloc_raw(
bmctx_t     ctx,
size_t       size)

```

bmmem_device_alloc_raw() allocates device memory as the input size.

| Parameter | Type  | Description                |
| --------- | ----- | -------------------------- |
| ctx       | Input | The BM context handle.     |
| size      | Input | The size of device memory. |

**bmmem_device_prealloc_raw**

```c++
bmmem_device_t    bmmem_device_prealloc_raw(
bmctx_t          ctx, 
bmmem_device_t  mem,
uint64_t          offset,
size_t            size)

```

bmmem_device_prealloc_raw() allows application to allocate memory from previously allocted device memory. The memory you want to allocate needs to fall in the previously allocated device memory.

| Parameter | Type  | Description                                           |
| --------- | ----- | ----------------------------------------------------- |
| ctx       | Input | The BM context handle.                                |
| mem       | Input | The previously allocated device memory.               |
| offset    | Input | The offset in the previously allocated device memory. |
| size      | Input | The size of device memory                             |

**bmmem_device_alloc**

```c++
bmmem_device_t   bmmem_device_alloc(
bmctx_t       ctx,
bmshape_t    *shape)

```

bmmem_device_alloc() allocates device memory as the input shape.

| Parameter | Type  | Description                 |
| --------- | ----- | --------------------------- |
| ctx       | Input | The BM context handle.      |
| shape     | Input | The shape of device memory. |

**bmmem_device_prealloc**

```c++
bmmem_device_t    bmmem_device_prealloc(
bmctx_t          ctx,
bmmem_device_t  mem,
uint64_t          offset,
bmshape_t       *shape)

```

| Parameter | Type  | Description                                           |
| --------- | ----- | ----------------------------------------------------- |
| ctx       | Input | The BM context handle.                                |
| mem       | Input | The previously allocated device memory.               |
| Offset    | Input | The offset in the previously allocated device memory. |
| shape     | Input | The shape of device memory.                           |

**bmmem_device_free**

```c++
void    bmmem_device_free(
bmctx_t          ctx, 
bmmem_device_t   mem)

```

bmmem_device_free() frees the device memory that are allocated by the above allocating functions.

| Parameter | Type  | Description               |
| --------- | ----- | ------------------------- |
| ctx       | Input | The BM context handle.    |
| mem       | Input | The device memory handle. |

**bmmem_host_alloc**

```c++
bmmem_host_t  bmmem_host_alloc(
bmctx_t          ctx, 
bmshape_t        *shape)

```

bmmem_host_alloc() always returns BM_ERR_NOT_SUPPORTED now.

**bmmem_host_free**

```c++
void    bmmem_host_free(
bmctx_t          ctx, 
bmmem_host_t   mem)

```

bmmem_host_free() always returns BM_ERR_NOT_SUPPORTED now.

**bmmem_device_size**

```c
size_t     bmmem_device_size(
bmctx_t            ctx, 
bmmem_device_t    mem)

```

bmmem_device_size() returns the device memory size.

| Parameter | Type  | Description               |
| --------- | ----- | ------------------------- |
| ctx       | Input | The BM context handle.    |
| mem       | Input | The device memory handle. |

**bmmem_device_addr**

```c
uint64_t    bmmem_device_addr(
bmctx_t            ctx, 
bmmem_device_t    mem)

```

bmmem_device_addr() returns the device memory address.

| Parameter | Type  | Description               |
| --------- | ----- | ------------------------- |
| ctx       | Input | The BM context handle.    |
| mem       | Input | The device memory handle. |

**bmmem_host_v_addr**

```c++
void*    bmmem_host_v_addr(
bmctx_t         ctx, 
bmmem_host_t   mem)

```

bmmem_host_v_addr() always returns BM_ERR_NOT_SUPPORTED now.

**bmmem_host_p_addr**

```c++
uint64_t   bmmem_host_p_addr(
bmctx_t         ctx, 
bmmem_host_t   mem)

```

bmmem_host_p_addr() always returns BM_ERR_NOT_SUPPORTED now.

**bm_memcpy_s2d**

```c++
bmerr_t     bm_memcpy_s2d(
bmctx_t           ctx, 
bmmem_device_t   dst, 
uint8_t*           src)

```

bm_memcpy_s2d() copy system memory data to device memory. s means system, d means device.

| Parameter | Type  | Description                |
| --------- | ----- | -------------------------- |
| ctx       | Input | The BM context handle.     |
| dst       | Input | The device memory handle.  |
| src       | Input | The system memory pointer. |

**bm_memcpy_d2s**

```c++
bmerr_t     bm_memcpy_d2s(
bmctx_t          ctx, 
uint8_t*          dst,
bmmem_device_t  src)

```

bm_memcpy_d2s copy device memory data to system memory.

| Parameter | Type  | Description                |
| --------- | ----- | -------------------------- |
| ctx       | Input | The BM context handle.     |
| dst       | Input | The system memory pointer. |
| src       | Input | The device memory handle.  |

**bmnet_register**

bmnet_register() registers a neuron network with bmnet info.

```c++
bmerr_t      bmnet_register(
bmctx_t         ctx, 
bmnet_info_t    *info, 
bmnet_t        *net)

```

| Parameter | Type   | Description                    |
| --------- | ------ | ------------------------------ |
| ctx       | Input  | The BM context handle.         |
| info      | Input  | The BM network info.           |
| net       | Output | The registered network handle. |

**bmnet_register_bmodel**

```c++
bmerr_t      bmnet_register_bmodel (
bmctx_t         ctx, 
char           *bmodel, 
bmnet_t        *net)

```

bmnet_register_bmodel() registers a neuron network with bmodel file.

| Parameter | Type   | Description                    |
| --------- | ------ | ------------------------------ |
| ctx       | Input  | The BM context handle.         |
| bmodel    | Input  | bmodel filename.               |
| net       | Output | The registered network handle. |

**bmnet_register_noalloc**

```c++
bmerr_t      bmnet_register_noalloc(
bmctx_t         ctx, 
bmnet_info_t    *info, 
bmnet_t        *net)

```

bmnet_register_noalloc() registers a compiled neuron network without allocating weight and neuron device memory.

| Parameter | Type   | Description                    |
| --------- | ------ | ------------------------------ |
| ctx       | Input  | The BM context handle.         |
| info      | Input  | The BM network info.           |
| net       | Output | The registered network handle. |

**bmnet_set_input_shape**

```c++
bmerr_t     bmnet_set_input_shape(
bmnet_t     net, 
shape_t     input_shape)

```

bmnet_set_input_shape () sets a input shape for a registered BM network. The bmodel support different input shapes, the API can set one of them.

| Parameter   | Type  | Description            |
| ----------- | ----- | ---------------------- |
| net         | Input | The BM network handle. |
| input_shape | Input | The input shape.       |

**bmnet_get_output_info**

```c++
bmerr_t     bmnet_get_output_info(
bmnet_t             net, 
bmnet_output_info_t  *output_info)

```

bmnet_get_output_info () sets a input shape for a registered BM network.

| Parameter   | Type   | Description            |
| ----------- | ------ | ---------------------- |
| net         | Input  | The BM network handle. |
| output_info | Output | The output info.       |

**bmnet_cleanup**

```c++
void       bmnet_cleanup(
bmnet_t    net)

```

bmnet_cleanup() cleans up a registered BM network.

| Parameter | Type  | Description            |
| --------- | ----- | ---------------------- |
| net       | Input | The BM network handle. |

**bmnet_run**

```c++
bmerr_t    bmnet_run(
bmnet_t  net)

```

bmnet_run() runs a registered BM network. You need load input and store output by yourself.

| Parameter | Type  | Description            |
| --------- | ----- | ---------------------- |
| net       | Input | The BM network handle. |

**bmnet_weight_devmem**

```c++
bmmem_device_t   bmnet_weight_devmem(
bmnet_t         net)

```

bmnet_weight_devmem() retrieves the weight device memory handler from a registered BM network.

| Parameter | Type  | Description            |
| --------- | ----- | ---------------------- |
| net       | Input | The BM network handle. |

**bmnet_neuron_devmem**

```c++
bmmem_device_t    bmnet_neuron_devmem(
bmnet_t         net)

```

bmnet_neuron_devmem() retrieves neuron device memory handler from a registered BM network.

| Parameter | Type  | Description            |
| --------- | ----- | ---------------------- |
| net       | Input | The BM network handle. |

**bmnet_input_devmem**

```c++
bmmem_device_t     bmnet_input_devmem(
bmnet_t        net)

```

bmnet_input_devmem() retrieves input device memory handler from a registered BM network.

| Parameter | Type  | Description            |
| --------- | ----- | ---------------------- |
| net       | Input | The BM network handle. |

**bmnet_output_devmem**

```c++
bmmem_device_t     bmnet_output_devmem(
bmnet_t        net)

```

bmnet_output_devmem() retrieves output device memory handler from a registered BM network.

| Parameter | Type  | Description            |
| --------- | ----- | ---------------------- |
| net       | Input | The BM network handle. |

**bmnet_import_weight_devmem**

```c++
bmerr_t    bmnet_import_weight_devmem(
bmnet_t           net,
bmmem_device_t   weight_mem)

```

bmnet_import_weight_devmem() imports weight device memory for a registered BM network. application should allocate weight device memory firstly, then call it to import weight memory. This function and bmnet_import_neuron_devmem() function are usually used with bmnet_register_noalloc() function. Application can register BM network without allocating weight and neuron device memory, and then use these two functions to import weight and neuron memory.

| Parameter  | Type  | Description                      |
| ---------- | ----- | -------------------------------- |
| net        | Input | The BM network handle.           |
| weight_mem | Input | The weight device memory handle. |

**bmnet_import_neuron_devmem**

```c++
bmerr_t    bmnet_import_neuron_devmem(
bmnet_t           net,
bmmem_device_t   neuron_mem)

```

bmnet_import_neuron_devmem() imports neuron device memory for a registered BM network. Application should allocate neuron device memory firstly, then call it to import neuron memory.

| Parameter  | Type  | Description                      |
| ---------- | ----- | -------------------------------- |
| net        | Input | The BM network handle.           |
| neuron_mem | Input | The neuron device memory handle. |

**bmnet_load_input**

```c++
bmerr_t      bmnet_load_input(
bmnet_t      net, 
uint8_t     *input)

```

bmnet_load_input() loads input data for a registered BM network.

| Parameter | Type  | Description             |
| --------- | ----- | ----------------------- |
| net       | Input | The BM network handle.  |
| input     | Input | The input data pointer. |

**bmnet_load_neuron**

```c++
bmerr_t     bmnet_load_neuron(
bmnet_t     net, 
uint64_t     neuron_offset,
int          neuron_size,
uint8_t      *neuron)

```

bmnet_load_neuron() loads neuron data for a registered BM network.

| Parameter     | Type  | Description                       |
| ------------- | ----- | --------------------------------- |
| net           | Input | The BM network handle.            |
| neuron_offset | Input | The offset of neuron buffer.      |
| neuron_size   | Input | The neuron buffer size.           |
| neuron        | Input | The pointer to the neuron buffer. |

**bmnet_store_output**

```c++
bmerr_t    bmnet_store_output (
bmnet_t    net,
uint8_t    *output)

```

bmnet_store_output() stores output data for a registered BM network. Application uses this function to copy output data from device memory to host memory.

| Parameter | Type  | Description                |
| --------- | ----- | -------------------------- |
| net       | Input | The BM network handle.     |
| output    | Input | The output buffer pointer. |

**bmnet_store_neuron**

```c++
bmerr_t     bmnet_store_neuron(
bmnet_t     net, 
uint64_t     neuron_offset, 
int          neuron_size,
uint8_t      *neuron)

```

bmnet_store_neuron() stores neuron data for a registered BM network. Application uses this function to copy neuron data from device memory to host memory.

| Parameter     | Type  | Description                       |
| ------------- | ----- | --------------------------------- |
| net           | Input | The BM network handle.            |
| neuron_offset | Input | The offset of neuron buffer.      |
| neuron_size   | Input | The neuron buffer size.           |
| neuron        | Input | The pointer to the neuron buffer. |

**bmnet_inference**

```c++
bmerr_t     bmnet_inference(
bmnet_t     net, 
uint8_t      *input,
uint8_t      *output)

```

bmnet_inference() runs inference with a registered BM network.

| Parameter | Type  | Description                |
| --------- | ----- | -------------------------- |
| net       | Input | The BM network handle.     |
| input     | Input | The input buffer pointer.  |
| output    | Input | The output buffer pointer. |





### BMKernel Library

**System API**

**bmk1880 register**

User allocates a BMKernel context by filling a bmk1880 info t structure and passing it to bmk1880 register function. The function returns a handle of the initialized context. 

In the bmk1880 info t structure: chip version is an integer describing the version of chip to work with, and can be 1880 or 1880; cmdbuf (short for “command buffer”) is a user-allocated buffer to contain generated hardware instructions and cmdbuf size describes its size in bytes. Note that user is responsible to free cmdbuf after the use of referring BMKernel context.

```c++
typedef struct { u32 chip_version; u8 *cmdbuf;
u32 cmdbuf_size;
} bmk1880_info_t;
void * bmk1880_register(bmk1880_info_t *info);

```

**bmk1880 cleanup**

bmk1880 cleanup frees the context previously allocated by bmk1880 register.

```c++
void bmk1880_cleanup(void *ctx);

```

**bmk1880 acquire cmdbuf**

bmk1880 acquire cmdbuf returns a buffer of hardware instructions generated so far and set (*size) to buffer’s valid size in bytes. The buffer is an array of cmd hdr t structures each containing one variable-sized generated hardware instruction.

```c++
u8 *bmk1880_acquire_cmdbuf(void *ctx, u32 *size);
typedef struct {
  u8 engine_id : 4; ...
  u8 len;
  u8 cmd [0];
} cmd_hdr_t;

```

In the cmd hdr t structure, engine id is the identifier of engine on which the contained in- struction is supposed to be executed. And len indicates in bytes the length of the hardware instruction immediately following this cmd hdr t structure.

**bmk1880 reset**

bmk1880 reset resets current BMKernel context to its initial state as returned by bmk1880 - register. This function is usually called after bmk1880 acquire cmdbuf to empty the cmdbuf buffer.

```c++
void bmk1880_reset(void *ctx); 

```

**bmk1880 parallel enable**

bmk1880 parallel enable claims that following computations on different engines can be executed with no synchornization with each other. This function enables engine-oriented parallel programming style.

```c++
void bmk1880_parallel_enable(void *ctx); 

```

**bmk1880 parallel disable**

bmk1880 parallel disable disables engine-oriented parallel programming style.

```c++
void bmk1880_parallel_disable(void *ctx); 

```

**bmk1880 create streams**

bmk1880 create streams creates nr streams streams, indexed 0 to (nr streams - 1), that following calls to bmk1880 set stream can refer to. This function enables dependency-oriented parallel programming style. Note this style can not be disabled once enabled.

```c++
void bmk1880_create_streams(void *ctx, int nr_streams); 

```

**bmk1880 destroy streams**

bmk1880 destroy streams destroys all the streams created by the previous call to bmk1880 - create streams and resets the system back to serial mode.

```c++
void bmk1880_destroy_streams(void *ctx); 

```

**bmk1880 set stream**

bmk1880 set stream set current stream to stream i that has been created by calling bmk1880 - create streams. Following computations will be put into this stream until another bmk1880 set - stream specifying a different stream index is called.

```c++
void bmk1880_set_stream(void *ctx, int i); 

```

**bmk1880 add dependency**

bmk1880 add dependency further restricts that the computation represented by before must take place strictly before that represented by after. Both before and after are pointers returned by some computation API.

```c++
void bmk1880_add_dependency(void *ctx, void *before, void *after); 

```

#### Computation API

During all kinds of computation, input values are first converted into 32-bit ones before any internal computation, and final 32-bit values are saturated into ranges that can be represented by the final 8-bit or 16-bit integer format. That is, if the value before saturation can be represented by the final integer format, it is unchanged. Otherwise it is saturated into the maximun or minimum in the final integer format, whichever is nearer to the original value. For example, if the final integer format is FMT_U8, then the representable maximum and minimum are 255 and 0 respectively. In this case, any value that is bigger than 255 becomes 255 after saturation, and values smaller than 0 are saturated into 0’s. 

About signedness, one general rule applies to all kinds of computation when not otherwise specified: the result is unsigned if and only if all input tensors or matrice are unsigned. A tensor or matrix is said to be signed if it is of format FMT_I8, unsigned if FMT_U8.

**fmt_t**

fmt t describes the type of basic data in a tensor or matrix. The naming consists of three parts. “FMT” is a fixed prefix. A following “I” or “U” stands for signed integer or unsigned integer respectively. “8” describes the bit-width of the type.

```c
typedef u32 fmt_t;
#define FMT_I8 4 
#define FMT_U8 9 

```

**shape_t**

shape t describes the shape of a tensor or matrix. shape t4 and shape t2 are used to construct shape t’s for tensor and matrix, respectively.

```c++
typedef struct { 
u32 dim; 
u32 n; 
u32 c; 
union { 
    u32 h; 
    u32 row; }; 
union { 
    u32 w; 
    u32 col; }; 
} shape_t; 
shape_t shape_t4(int n, int c, int h, int w); 
shape_t shape_t2(int row, int col);

```

**stride_t**

stride t describes the stride of a tensor or matrix. stride t4 and stride t2 are used to construct stride t’s for tensor and matrix, respectively.

```c++
typedef struct { 
    u32 n; 
    u32 c; 
union { 
    u32 h; 
    u32 row; 
    }; 
union { 
    u32 w; 
    u32 col; 
    }; 
} stride_t; 
stride_t stride_t4(int n, int c, int h, int w); stride_t stride_t2(int row, int col); 

```

**tensor lmem**

tensor lmem represents a tensor or matrix in lmem. fmt, shape, stride are as explained above. If stride is NULL, aligned will be referred as indication of two frequently used stride values.

```c++
typedef struct { 
  fmt_t fmt; 
  shape_t shape; 
  stride_t *stride; 
   bool aligned; 
   ...
} tensor_lmem; 

```

For tensors, if aligned is false, the stride values are as in the default unaligned stride on page 5. If aligned is true, the values are as in the default aligned stride on page 5. For matrice, stride values are computed by the shapes of corresponding specially shaped tensors, following the same rule.

**tensor gmem**

tensor gmem represents a tensor or matrix in gmem.

```c++
typedef struct { 
   u64 addr; 
   shape_t shape; 
   stride_t stride; 
} tensor_gmem; 

```

**bmk1880 chip info**

bmk1880 chip info returns a structure describing design parameters of the BM1880 chip.

```c++
typedef struct {
   u32 version;
   u32 npu_num;
   u32 eu_num;
   u32 lmem_size;
   u32 lmem_banks;
   u32 lmem_bank_size; 
} bmk1880_chip_info_t; 
bmk1880_chip_info_t bmk1880_chip_info(); 

```

**bmk1880 tl prealloc**

bmk1880 tl prealloc allocates a tensor lmem structure on heap memory, and constructs it as dictated by parameters. The parameter la is the starting address in lmem. The tensor lmem’s aligned field is set to false. If the allocation succeeds, a pointer to the constructed structure is returned, NULL otherwise.



```c++
tensor_lmem * bmk1880_tl_prealloc( 
  void *ctx,
  laddr_t la ,
  shape_t s, 
  fmt_t fmt); 

```

**bmk1880 tl prealloc align**

Same as bmk1880 tl prealloc, except the aligned field is set to true.

```c++
tensor_lmem * bmk1880_tl_prealloc_align( 
  void *ctx,
  laddr_t la ,
  shape_t s, 
  fmt_t fmt); 

```

**bmk1880 tl alloc**

bmk1880 tl alloc allocates a tensor lmem structure on heap memory, and constructs it as dic- tated by parameters. Unlike in bmk1880 tl prealloc, the starting address is not determined from parameters, but assigned by BMKernel automatically. BMKernel manages the starting addresses in lmem by a simple stack. The starting address in each returned tensor lmem increases mono- tonically against successive bmk1880 tl alloc calls. And the last allocated tensor lmem must be freed first, using function bmk1880 tl free explained soon. If the available memory in lmem is not enough to satisfy an allocation request, or some other error occurs, a NULL pointer is returned.

```c++
tensor_lmem * bmk1880_tl_alloc( 
  void *ctx,
  shape_t s,
  fmt_t fmt , 
  u32 ctrls);

```

- ***tensor lmem’s aligned field is set to false when ctrls is CTRL_NULL, and true when CTRL_AL.***

  

**bmk1880 tl alloc bank**

bmk1880 tl alloc bank allocates memory from a specific lmem bank, as dictated by the bank id parameter.

```c++
tensor_lmem * bmk1880_tl_alloc_bank( 
  void *ctx,
  u32 bank_id ,
  shape_t s, 
  fmt_t fmt , 
  u32 ctrls); 

```

**bmk1880 tl free**

bmk1880 tl free frees the tensor lmem structure allocated by bmk1880 tl prealloc, bmk1880 tl pre- alloc align, bmk1880 tl alloc and bmk1880 tl alloc bank back to heap memory. If the structure is allocated by bmk1880 tl alloc or bmk1880 tl alloc bank, bmk1880 tl free also increases the avail- able lmem memory managed by BMKernel and checks that the last allocate, first free rule is obeyed (see bmk1880 tl alloc).

```c++
void bmk1880_tl_free(void ctx, tensor_lmem tlp);

```

**bmk1880 gdma copy gmem**

bmk1880 gdma copy gmem instructs DMA to copy tensor or matrix within gmem. src and dst must be both tensors or matrice and must contain 8-bit basic data only. The shapes of src and dst may be different, as long as their total numbers of basic data equal. When src and dst are tensors, ctrls can be CTRL_TP, indicating N/C-transposition. In other cases, ctrls must be CTRL_NULL.

```c++
void * bmk1880_gdma_copy_gmem( 
  void *ctx,
  tensor_gmem *dst , 
  tensor_gmem *src , 
  ctrl_t ctrls); 

```

**bmk1880 gdma copy lmem**

bmk1880 gdma copy lmem instructs DMA to copy a tensor (not matrix) within lmem, from src to dst. The shapes of src and dst may be different, as long as their total numbers of basic data equal. The basic data must be 8-bit.

```c++
void * bmk1880_gdma_copy_lmem( 
  void *ctx,
  tensor_lmem *dst , 
  tensor_lmem *src); 

```

**bmk1880 gdma load**

bmk1880 gdma load instructs DMA to copy a tensor or matrix from gmem to lmem. The tensor or matrix starts at gaddr in gmem, and is strided by default values. When ctrls is CTRL_TP (instead of CTRL_NULL), it indicates N/C-transposition for a tensor, or row/column-transposition for a matrix. The basic data must be 8-bit.

```c++
void * bmk1880_gdma_load( 
  void *ctx,
  tensor_lmem *t,
  u64 gaddr , 
  ctrl_t ctrls); 

```

**bmk1880 gdma store**

Similar to bmk1880 gdma load, but copies the tensor or matrix from lmem to gmem.

```c++
void * bmk1880_gdma_store( 
  void *ctx,
  tensor_lmem *t,
  u64 gaddr , 
  ctrl_t ctrls); 

```

**bmk1880 gdma load stride**

Similar to bmk1880 gdma load, but enables users to specify stride values in gmem.

```c++
void * bmk1880_gdma_load_stride( 
  void *ctx,
  tensor_lmem *t,
  u64 gaddr , 
  stride_t stride , 
  ctrl_t ctrls); 

```

**bmk1880 gdma store stride**

Similar to bmk1880 gdma store, but enables users to specify stride values in gmem.

```c++
void * bmk1880_gdma_store_stride( 
  void *ctx,
  tensor_lmem *t,
  u64 gaddr , 
  stride_t stride , 
  ctrl_t ctrls); 

```

**bmk1880 gdma lrn shift**

bmk1880 gdma lrn shift instructs DMA to compute a tensor (not matrix) dst from tensor src, both of which are of same shape (N, C, H, W ). If right shift is true, the computation copies datum at index (ni, ci, hi, wi) in tensor src into index (ni, ci + lrn step, hi, wi) in tensor dst for each 0 ≤ ci < C − lrn step, and set datum at index (ni, ci, hi, wi) in tensor dst to zero for each 0 ≤ ci < lrn step. If right shift is false, the computation copies datum at index (ni, ci, hi, wi) in tensor src into index (ni, ci − lrn step, hi, wi) in tensor dst for each lrn step ≤ ci < C, and set datum at index (ni, ci, hi, wi) in tensor dst to zero for each C − lrn step ≤ ci < C. The basic data must be 8-bit.

```c++
void * bmk1880_gdma_lrn_shift( 
  void *ctx,
  tensor_lmem *dst , 
  tensor_lmem *src , 
  bool right_shift , 
  int lrn_step); 

```

**bmk1880 tpu mul**

bmk1880 tpu mul instructs TPU to compute resi = (ai × bi) ≫ rshift width for each datum ai in tensor a and bi in tensor b, where resi, ai and bi are of same index. All tensors must be of same shape, and the basic data in all tensor lmem structures must be 8-bit. If the result is a 16-bit tensor, res high and res low represent its high and low 8-bit parts, respectively. res high should be NULL if the result is 8-bit. rshift width indicates the bits to be shifted to right for each result value before saturation.

```c++
typedef struct { 
  tensor_lmem *res_high; 
  tensor_lmem *res_low; 
  tensor_lmem *a; 
  tensor_lmem *b;
  int rshift_width; 
} bmk1880_mul_param_t;

void * bmk1880_tpu_mul(void *ctx, const bmk1880_mul_param_t *p); 

```

**bmk1880 tpu mul const**

Similar to bmk1880 tpu mul, but tensor b is replaced by an 8-bit constant. The constant is signed if b is signed is true, unsigned otherwise.

```c++
typedef struct { 
  tensor_lmem *res_high; 
  tensor_lmem *res_low; 
  tensor_lmem *a;s8 b;
  bool b_is_signed;
  int rshift_width; 
} bmk1880_mul_const_param_t;

void * bmk1880_tpu_mul_const(void *ctx, const 
bmk1880_mul_const_param_t *p); 

```

**bmk1880 tpu mac**

bmk1880 tpu mac instructs TPU to compute resi = (ai × bi + (resi ≪ lshift width)) ≫ rshift width for each datum ai in tensor a, bi in tensor b and resi represented by res high and res low together, where resi, ai and bi are of same index. All tensors must be of same shape, and the basic data in all tensor lmem structures must be 8-bit. The result is a 16-bit tensor if res is int8 is false, or a 8-bit tensor otherwise. rshift width indicates the bits to be shifted to right for each result value before saturation. Note that res high and res low are used both as input resi’s and output resi’s. Input resi’s are fixed to be 16-bit so that both res high and res low must be non-NULL. When the result is a 8-bit tensor, it is stored into res low.

```c++
typedef struct { 
  tensor_lmem *res_high; 
  tensor_lmem *res_low; 
  bool res_is_int8; 
  tensor_lmem *a; 
  tensor_lmem *b; 
  int lshift_width; int rshift_width; 
} bmk1880_mac_param_t;

void * bmk1880_tpu_mac(void *ctx, const bmk1880_mac_param_t *p); 

```

**bmk1880 tpu mac const**

Similar to bmk1880 tpu mac, but tensor b is replaced by an 8-bit constant. The constant is signed if b is signed is true, unsigned otherwise.

```c++
typedef struct { 
  tensor_lmem *res_high; 
  tensor_lmem *res_low; 
  bool res_is_int8; 
  tensor_lmem *a;
  s8 b;
  bool b_is_signed;
  int lshift_width;
  int rshift_width; 
} bmk1880_mac_const_param_t;

void * bmk1880_tpu_mac_const(void *ctx, const 
bmk1880_mac_const_param_t *p); 

```

**bmk1880 tpu add**

bmk1880 tpu add instructs TPU to compute resi = ai + bi for each datum ai in tensor a and bi in tensor b, where resi, ai and bi are of same index. All tensors must be of same shape, and the basic data in all tensor lmem structures must be 8-bit. Tensor a and tensor b must all be 16-bit so that a high and b high must not be NULL. If the result is a 16-bit tensor, res high and res low represent its high and low 8-bit parts, respectively. res high should be NULL if the result is 8-bit.

```c++
typedef struct { 
  tensor_lmem *res_high; 
  tensor_lmem *res_low; 
  tensor_lmem *a_high; 
  tensor_lmem *a_low; 
  tensor_lmem *b_high; 
  tensor_lmem *b_low; 
} bmk1880_add_param_t;

void * bmk1880_tpu_add(void *ctx, const bmk1880_add_param_t *p); 

```

**bmk1880 tpu add const**

Similar to bmk1880 tpu add, but tensor b is replaced by a 16-bit constant. The constant is signed if b is signed is true, unsigned otherwise.

```c++
typedef struct { 
  tensor_lmem *res_high; 
  tensor_lmem *res_low; 
  tensor_lmem *a_high; 
  tensor_lmem *a_low; 
  s16 b;
  bool b_is_signed; 
} bmk1880_add_const_param_t;

void * bmk1880_tpu_add_const(void *ctx, const bmk1880_add_const_param_t *p); 

```

**bmk1880 tpu sub**

bmk1880 tpu sub instructs TPU to compute resi = ai − bi for each datum ai in tensor a and bi in tensor b, where resi, ai and bi are of same index. All tensors must be of same shape, and the basic data in all tensor lmem structures must be 8-bit. Tensor a and tensor b must all be 16-bit so that a high and b high must not be NULL. The result must be signed integers so that the fmt t field in res high and res low must be FMT_I8. If the result is a 16-bit tensor, res high and res low represent its high and low 8-bit parts, respectively. res high should be NULL if the result is 8-bit.

```c++
typedef struct { 
  tensor_lmem *res_high; 
  tensor_lmem *res_low; 
  tensor_lmem *a_high; 
  tensor_lmem *a_low;  
  tensor_lmem *b_high; 
  tensor_lmem *b_low; 
} bmk1880_sub_param_t;

void * bmk1880_tpu_sub(void *ctx, const bmk1880_sub_param_t *p); 

```

**bmk1880 tpu max**

bmk1880 tpu max instructs TPU to compute resi = max(ai,bi) for each datum ai in tensor a and bi in tensor b, where resi, ai and bi are of same index. All tensors must be of same shape, and the basic data in all tensor lmem structures must be 8-bit. Tensor a and tensor b must both be signed or unsigned at the same time.

```c++
typedef struct { 
  tensor_lmem *max; 
  tensor_lmem *a; 
  tensor_lmem *b; 
} bmk1880_max_param_t;

void * bmk1880_tpu_max(void *ctx, const bmk1880_max_param_t *p); 

```

**bmk1880 tpu min**

Similar to bmk1880 tpu max, but computes resi = min(ai, bi).

```c++
typedef struct { 
  tensor_lmem *min; 
  tensor_lmem *a; 
  tensor_lmem *b; 
} bmk1880_min_param_t;

void * bmk1880_tpu_min(void *ctx, const bmk1880_min_param_t *p); 

```

**bmk1880 tpu min const**

Similar to bmk1880 tpu min, but tensor b is replaced by an 8-bit constant. The constant is signed if b is signed is true, unsigned otherwise.

```c++
typedef struct { 
  tensor_lmem *min; 
  tensor_lmem *a; 
  s8 b; 
  bool b_is_signed;
} bmk1880_min_const_param_t; 

void * bmk1880_tpu_min_const(void *ctx, const bmk1880_min_const_param_t *p); 

```

**bmk1880 tpu arith shift**

bmk1880 tpu arith shift instructs TPU to compute resi = ai ≫ bitsi for each datum ai in tensor a and bitsi in tensor bits, where resi, ai and bitsi are of same index. All tensors must be of same shape, and the basic data in all tensor lmem structures must be 8-bit. Tensor a must be 16-bit and signed so that the fmt fields in a high and a low must be FMT_I8. Tensor bits must be signed and every datum in it must range in [−16, 16]. The result tensor must be 16-bit so that res high must be non-NULL.

```c++
typedef struct { 
  tensor_lmem *res_high; 
  tensor_lmem *res_low; 
  tensor_lmem *a_high; 
  tensor_lmem *a_low; 
  tensor_lmem *bits; 
} bmk1880_arith_shift_param_t; 

void * bmk1880_tpu_arith_shift(void *ctx, const bmk1880_arith_shift_param_t *p); 

```

**bmk1880 tl and int8**

bmk1880 tpu and int8 instructs TPU to compute resi = ai ∧ bi for each datum ai in tensor a and bi in tensor b, where resi, ai and bi are of same index. All tensors must be of same shape, and the basic data in all tensor lmem structures must be 8-bit.

```c++
typedef struct { 
  tensor_lmem *res; 
  tensor_lmem *a; 
  tensor_lmem *b; 
} bmk1880_and_int8_param_t;

void * bmk1880_tpu_and_int8(void *ctx, const 
bmk1880_and_int8_param_t *p); 

```

**bmk1880 tpu and int16**

Similar to bmk1880 tpu and int8, but all input and output tensors are 16-bit. So res high, a high and b high must be non-NULL.

```c++
typedef struct { 
  tensor_lmem *res_high; 
  tensor_lmem *res_low; 
  tensor_lmem *a_high; 
  tensor_lmem *a_low; 
  tensor_lmem *b_high; 
  tensor_lmem *b_low; 
} bmk1880_and_int16_param_t;

void * bmk1880_tpu_and_int16(void *ctx, const 
bmk1880_and_int16_param_t *p); 

```

**bmk1880 tpu or int8**

Similar to bmk1880 tpu and int8, but computes resi = ai ∨ bi.

```c++
typedef struct {
  tensor_lmem *res; 
  tensor_lmem *a; 
  tensor_lmem *b; 
} bmk1880_or_int8_param_t;

void * bmk1880_tpu_or_int8(void *ctx, const 
bmk1880_or_int8_param_t *p); 

```

**bmk1880 tpu or int16**

Similar to bmk1880 tpu and int16, but computes resi = ai ∨ bi.

```c++
typedef struct { 
  tensor_lmem *res_high;
  tensor_lmem *res_low; 
  tensor_lmem *a_high; 
  tensor_lmem *a_low; 
  tensor_lmem *b_high; 
  tensor_lmem *b_low; 
} bmk1880_or_int16_param_t;

void * bmk1880_tpu_or_int16(void *ctx, const 
bmk1880_or_int16_param_t *p); 

```

**bmk1880 tpu xor int8**

Similar to bmk1880 tpu and int8, but computes resi = ai ⊕ bi.

```c++
typedef struct { 
  tensor_lmem *res;
  tensor_lmem *a; 
  tensor_lmem *b; 
} bmk1880_xor_int8_param_t;

void * bmk1880_tpu_xor_int8(void *ctx, const 
bmk1880_xor_int8_param_t *p); 

```

**bmk1880 tpu xor int16**

Similar to bmk1880 tpu and int16, but computes resi = ai ⊕ bi.

```c++
typedef struct { 
  tensor_lmem *res_high;   
  tensor_lmem *res_low; 
  tensor_lmem *a_high; 
  tensor_lmem *a_low; 
  tensor_lmem *b_high; 
  tensor_lmem *b_low; 
} bmk1880_xor_int16_param_t;

void * bmk1880_tpu_xor_int16(void *ctx, const 
bmk1880_xor_int16_param_t *p); 

```

**bmk1880 tpu copy**

bmk1880 tpu copy instructs TPU to copy tensors within lmem, from src to dst. The basic data must be 8-bit.

```c++
typedef struct { 
  tensor_lmem *dst; 
  tensor_lmem *src; 
} bmk1880_copy_param_t; 

void * bmk1880_tpu_copy(void *ctx, const bmk1880_copy_param_t *p) ; 

```

**bmk1880 tpu copy with stride**

Similar to bmk1880 tpu copy, but user provides stride t structures specifying the layouts of ten- sors dst and src. The basic data must be 8-bit.

```c++
typedef struct { 
  tensor_lmem *dst; 
  stride_t dst_stride; 
  tensor_lmem *src; 
  stride_t src_stride; 
} bmk1880_copy_with_stride_param_t; 

void * bmk1880_tpu_copy_with_stride(
void *ctx,
const bmk1880_copy_with_stride_param_t *p); 

```

**bmk1880 tpu mdsum**

bmk1880 tpu mdsum instructs TPU to compute a tensor res of shape (1,C,1,1) from tensor a of shape (N,C,H,W). Every datum resci of index (0,ci,0,0) in tensor res is computed as

  ![img](https://developer-assets.sophon.cn/sophon-developer-prod/editor/19/05/07/20/5cd17c09a8be6.png)  

where an*i*,c*i,*h*i*,w*i* is a datum of index (ni,ci,hi,wi) in tensor a. The basic data in all tensor lmem structures must be 8-bit. If the result is a 16-bit tensor, res high and res low represent its high and low 8-bit parts, respectively. Res_high should be NULL if the result is 8-bit. a and res must both be signed or unsigned at the same time.

```c++
typedef struct { 
  tensor_lmem *res_high; 
  tensor_lmem *res_low; 
  tensor_lmem *a; 
} bmk1880_mdsum_param_t;

void * bmk1880_tpu_mdsum(void *ctx, const bmk1880_mdsum_param_t * p); 

```

**bmk1880 tpu lut**

bmk1880 tpu lut instructs TPU to compute a tensor res from tensor idx, by using tensor table as a lookup table and values in tensor idx as indice. Tensor table must be of shape (1, slices, 16, 16), where slices is the number of lmem slices. Tensor idx and tensor res must be of same shape. Assuming their shape is (N,C,H,W), the datum resi of index (ni,ci,hi,wi) in tensor res is computed from idxi of same index (ni, ci, hi, wi) in tensor idx as resi = tablei , where tablei is of index (0, ct, idxi , idxi mod 16) in tensor table, and ct is the index of lmem slice the datum idxi 16 resides in. The basic data in all tensor lmem structures must be 8-bit.

```c++
typedef struct { 
  tensor_lmem *ofmap; 
  tensor_lmem *ifmap; 
  tensor_lmem *table; 
} bmk1880_lut_param_t;

void * bmk1880_tpu_lut(void *ctx, const bmk1880_lut_param_t *p); 


```

**bmk1880 tpu relu**

bmk1880 tpu relu instructs TPU to compute resi = max(0,ai) for each datum ai in tensor a, where resi and ai are of same index. The basic data in all tensor lmem structures must be 8-bit.

```c++
typedef struct { 
  tensor_lmem *ofmap; 
  tensor_lmem *ifmap; 
} bmk1880_relu_param_t;

void * bmk1880_tpu_relu(void *ctx, const bmk1880_relu_param_t *p) ; 

```

**bmk1880 tpu conv**

bmk1880 tpu conv instructs TPU to compute a tensor ofmap from tensor ifmap, weight and bias, by using ifmap as input feature map, weight as convolution kernel and bias as bias to be added into the convolution result. relu enable may be true, indicating ReLU activations after adding bias values but before shifting every basic datum. rshift width specifies the number of bits to shift every basic datum rightward after optional ReLU activations.

```c++
typedef struct { 
  tensor_lmem *ofmap; 
  tensor_lmem *ifmap; 
  tensor_lmem *weight; 
  tensor_lmem *bias;
  u8 ins_h, ins_last_h; 
  u8 ins_w, ins_last_w; 
  u8 pad_top ,pad_bottom;
  u8 pad_left , pad_right;
  u8 stride_h , stride_w
  u8 dilation_h , dilation_w; 
  bool relu_enable; 
  int rshift_width;
} bmk1880_conv_param_t; 

void * bmk1880_tpu_conv(void *ctx, const bmk1880_conv_param_t *p) ; 

```

- ***ofmap and ifmap must be aligned (see BMKernel 1880 Guide.pdf).***

weight is of a special layout which is very different from that described in programming model(see BMKernel 1880 Guide.pdf). If ifmap is of shape (Nin, Cin, Hin, Win), ofmap is of shape (Nout, Cout, Hout, Wout) and convolution kernels are of shape (Hkernel, Wkernel), then weight should be of shape (Cin, Cout, Hkernel, Wkernel).

The layout of weight, however, is as if it is of shape (1,Cout,Hkernel ×Wkernel,Cin). This special layout can be precisely defined by applying the following stride values to weight’s logical shape (Cin, Cout, Hkernel, Wkernel):

![img](https://developer-assets.sophon.cn/sophon-developer-prod/editor/19/05/07/20/5cd17d4343668.png)

  bias may be NULL, indicating no bias values. If it is non-NULL, and assume ofmap is of shape (N, C, H, W ), then bias must be a 16-bit tensor of shape (1, C, 1, 1). Since a 16-bit tensor is stored as two 8-bit tensors in lmem, bias’s tensor lmem structure must be of shape (2,C,1,1) and must be unaligned (see unaligned stride values in section 2.4 BMKernel 1880 Guide.pdf). During the phase of adding bias, the value of datum at index (0,ci,0,0) in the 16-bit tensor are added to all data in ofmap whose C-dimension index is ci.

param contains detailed convolution parameters that can be classified into four categories by their functions. They are insertion, padding, striding and dilations parameters, which are detailed below. Insertion parameters specify the number of zeros to be inserted into specific locations within ifmap. They include ins h, ins last h, ins w and ins last w. ins h specifies the number of zeros to be inserted after every non-last basic datum, along the H-dimension. Consider ifmap of shape (N, C, H, W ) for example. After inserting zeros, ifmap′ will be of shape (N, C, H′, W ), where H′ = 1 + (H − 1) × (ins h + 1). Denoting as xni,ci,hi,wi the value of basic datum at index (ni,ci,hi,wi) of tensor ifmap, and as x′ni,ci,hi,wi the value of that of tensor ifmap′, the following holds:

![img](https://developer-assets.sophon.cn/sophon-developer-prod/editor/19/05/07/20/5cd17d5d088a7.png)

  ins last h specifies the number of zeros to be inserted only after every last basic datum. Similarly, ins w and ins last w specify the number of zeros to be inserted along the W -dimension. Padding parameters specify the number of zeros to be inserted around elements within ifmap. pad top specifies the number of zeros to be inserted before every first basic datum along the H-dimension. pad bottom specifies the number after every last basic datum along the H-dimension. Similary, pad left and pad right specify the number along the W-dimension. Striding parameters specify the number of basic data convolution kernel should stride over after each convolution step. stride h and stride w specify the number along the H-dimension and W-dimension, respectively. Dilation parameters specify the dilation of the convolution kernel weight. That is, (stride h − 1) zeros are inserted between each two basic data along the H-dimension. Similary (stride w − 1) zeros are inserted along the W-dimension.

**bmk1880 tpu winograd**

Similar to bmk1880 tpu conv, but use winograd algorithm to accelerate the computation. More- over, weight must contain only 3 × 3 kernels and must be default strided in lmem (see section 2.4 BMkernel 1880 Guide.pdf). The other parameters, including those in param, are similar to those of same names in function bmk1880 tpu conv (see section 4.41 BMkernel 1880 Guide.pdf).

```c++
typedef struct { 
  tensor_lmem *ofmap; 
  tensor_lmem *ifmap; 
  tensor_lmem *weight; 
  tensor_lmem *bias;
  u8 ins_h, ins_last_h; 
  u8 ins_w, ins_last_w; 
  u8 pad_top , pad_bottom; 
  u8 pad_left , pad_right;
  bool relu_enable; 
  int rshift_width;
} bmk1880_winograd_param_t; 

void * bmk1880_tpu_winograd(void *ctx, const bmk1880_winograd_param_t *p); 

```

**bmk1880 tpu depthwise**

Similar to bmk1880 tpu conv, but computes a depthwise convolution. Moreover, weight is default strided in lmem (see section 2.4 BMkernel 1880 Guide.pdf ). The other parameters, including those in param, are similar to those of same names in function bmk1880 tpu conv.

```c++
typedef struct { 
  tensor_lmem *ofmap; 
  tensor_lmem *ifmap; 
  tensor_lmem *weight; 
  tensor_lmem *bias;
  u8 ins_h, ins_last_h; 
  u8 ins_w, ins_last_w; 
  u8 pad_top ,pad_bottom;
  u8 pad_left , pad_right;
  u8 stride_h , stride_w; 
  int rshift_width; 
} bmk1880_depthwise_param_t;

void * bmk1880_tpu_depthwise(void *ctx, const 
bmk1880_depthwise_param_t *p); 

```

**bmk1880 tpu max pooling**

bmk1880 tpu max pooling instructs TPU to compute a tensor ofmap from tensor ifmap, by doing a (kh × kw) max pooling over ifmap. The size parameters of pooling kernel, kh and kw, are specified in param. Other parameters in param are similar to those of same names in bmk1880 - conv param t . 

- ***ofmap and ifmap must be aligned.***

```c++
typedef struct { 
  tensor_lmem *ofmap; 
  tensor_lmem *ifmap; 
  u8 kh, kw; 
  u8 ins_h, ins_last_h; 
  u8 ins_w, ins_last_w; 
  u8 pad_top , pad_bottom;
  u8 pad_left , pad_right;
  u8 stride_h , stride_w; 
} bmk1880_max_pooling_param_t;

void * bmk1880_tpu_max_pooling(void *ctx, const 
bmk1880_max_pooling_param_t *p); 

```

**bmk1880 tpu avg pooling**

Similar to bmk1880 tpu max pooling, but does an average pooling over ifmap as controlled by avg pooling const. At every pooling step, all related basic data in ifmap are summed together, multiplied by avg pooling const, and then shifted rightward by rshift width bits.

```c++
typedef struct { 
  tensor_lmem *ofmap; 
  tensor_lmem *ifmap; 
  u8 kh, kw; 
  u8 ins_h, ins_last_h; 
  u8 ins_w, ins_last_w; 
  u8 pad_top , pad_bottom;
  u8 pad_left , pad_right;
  u8 stride_h , stride_w; 
  u8 avg_pooling_const; 
  int rshift_width; 
} bmk1880_avg_pooling_param_t;

void * bmk1880_tpu_avg_pooling(void *ctx, const 
bmk1880_avg_pooling_param_t *p); 

```

**bmk1880 tpu matrix mac**

bmk1880 tpu matrix mac instructs TPU to compute a matrix res by multiplying left matrix left with right matrix right, and then add matrix bias (if not NULL), and finally shift to right by rshift width bits. Noth that all tensor lmem structures involved must be matrice instead of tensors. ctrls may have CTRL_RELU or CTRL_RA flag set, but not both. After adding bias but before right shifting, ReLU activations are performed in which negative values are rectified to 0 if ctrls is CTRL_RELU, or the original values in res are shifted leftward by lshift width bits and then added into the results if ctrls is CTRL_RA. res is int8 indicates whether the result is 8-bit or 16-bit.

The use of res matrix is unusual when ctrls is CTRL_RA or when res is int8 is false. Assume that the result is a matrix of shape (R,C). When ctrls is CTRL_RA, the original result is a 16-bit matrix of shape (R,C) represented by res. Since a 16-bit matrix’s high and low 8-bit parts are stored separately as two 8-bit matrice in lmem, res’s tensor lmem structure must be of 8-bit format (FMT_I8 or FMT_U8), must be of shape (R × 2, C), and must be aligned (see aligned stride values in section 2.4 BMkernel 1880 Guide.pdf). When res is int8 is false, the final result is a 16-bit matrix similarly represented by res. When ctrls is CTRL_RA but res is int8 is true, the original result is 16-bit while the final result is 8-bit. In this case, only the low 8-bit parts (located at lower addresses) of the res matrix are written with the final result. In the final case where both the original and final result are 8-bit matrice, res is a normal 8-bit matrix of shape (R,C).

Note that bias is different from those in bmk1880 tpu conv, bmk1880 winograd or bmk1880 - tpu depthwise. Firstly, it is a matrix. Moreover, if res is of shape (R,C), then bias must be a 16-bit matrix of shape (1,C). Since a 16-bit matrix’s high and low 8-bit parts are stored separately as two 8-bit matrice in lmem, bias’s tensor lmem structure must be of shape (2,C) and must be aligned 

res, left, right and bias must all be aligned.

```c++
typedef struct { 
  tensor_lmem *res; 
  tensor_lmem *left; 
  tensor_lmem *right;   
  tensor_lmem *bias; 
  int lshift_width; 
  int rshift_width; 
  bool res_is_int8; 
  ctrl_t ctrls; 
} bmk1880_matrix_mac_param_t;

void * bmk1880_tpu_matrix_mac(void *ctx, const 
bmk1880_matrix_mac_param_t *p); 

```

**bmk1880 tpu matrix mac 2**

bmk1880 tpu matrix mac 2 instructs TPU to compute a matrix res by multiplying left matrix left with right matrix right. left, right and res must be tensors, though the computation is matrix multiplication. res and left must be of shape (1, 256, 1, 256). right must be of shape (256, 16, 1, 16). The basic data in all tensor lmem structures must be 8-bit.

```c++
typedef struct { 
  tensor_lmem *res; 
  tensor_lmem *left; 
  tensor_lmem *right; 
} bmk1880_matrix_mac_2_param_t; 

void * bmk1880_tpu_matrix_mac_2(void *ctx , const bmk1880_matrix_mac_2_param_t *p); 


```



### BMNet Library

**TensorOp**

TensorOp represents a BMNET IR, which is a bridge between front end and back end. it provides lots of member method to set information to or get from it. Below is the prototype:

```c++
namespace bmnet {
class TensorOp {
public:
  int input_shape_size();
  int output_shape_size();
  const TensorShape& input_shape(int index);
  const TensorShape& output_shape(int index);
  TensorShape* add_output_shape();
  u64 global_input(int index);
  u64 global_output(int index);
  TGCustomizedParameter* mutable_tg_customized_param(); 
  const TGCustomizedParameter& tg_customized_param();
};
}

```

**TensorOp::input_shape_size**

```
void TensorOp::input_shape_size()

```

  Return the number of inputs.

**TensorOp::output_shape_size**

```c++
void TensorOp::output_shape_size()

```

Return the number of outputs.

**TensorOp::input_shape**

const TensorShape& TensorOp::input_shape( int index)

```c++
const TensorShape& TensorOp::input_shape( int index)

```

Return shape of input by index.

| Parameter | Type | Description                                    |
| --------- | ---- | ---------------------------------------------- |
| index     | int  | [Required] index of input that to be returned. |

**TensorOp::output_shape**

```c++
const TensorShape& TensorOp::output_shape(int index)

```

Return shape of output by index.

| Parameter | Type | Description                                     |
| --------- | ---- | ----------------------------------------------- |
| index     | int  | [Required] index of output that to be returned. |

**TensorOp::add_output_shape**

```c++
TensorShape* TensorOp::add_output_shape() 

```

Return a mutable pointer to a new added TensorShape of outputs. The returned TensorShape could be modified latter.

**TensorOp::global_input**

```c++
u64 TensorOp::global_input(int index) 

```

Return offset of input tensor by index, while it was stored in device memory.

| Parameter | Type | Description                                    |
| --------- | ---- | ---------------------------------------------- |
| index     | int  | [Required] index of input that to be returned. |

**TensorOp::global_output**

```c++
u64 TensorOp::global_output(int index) 

```

Return offset of output tensor by index, while it was stored in device memory.

| Parameter | Type | Description                                     |
| --------- | ---- | ----------------------------------------------- |
| index     | int  | [Required] index of output that to be returned. |

**TensorOp::mutable_tg_customized_param**

```c++
TGCustomizedParameter* TensorOp::mutable_tg_customized_param() 

```

Return a mutable pointer to parameters of customized BMNET IR.

**TensorOp::tg_customized_param**

```c++
const TGCustomizedParameter& TensorOp::tg_customized_param() 

```

Return reference of customized BMNET IR’s paramters.

**CustomizedCaffeLayer**

CustomizedCaffeLayer is abstract class, which is used to implement a Layer to convert CAFFE Layer into BMNet IR(please refer to Chapter 5 for details about BMNet IR). If you want to introduce a customized CAFFE layer into BMNet, please inherit this class and implement all pure virtual functions of it. The CustomizedCaffeLayer inherits from CaffeLayer/Layer class. Below are the prototypes of them:

```c++
namespace bmnet {
class Layer {
 public:
   Layer();
   virtual  ~Layer(void);
   virtual  std::string layer_name() = 0;
   virtual  void dump () = 0;
   virtual  void codegen(TensorOp *op) = 0;

protected:
   void add_output_offset(int offset);
};
} 

namespace bmnet {

class CaffeLayer : public Layer { 
public:
   CaffeLayer(){}
   virtual ~CaffeLayer(void); 
protected:
   caffe::LayerParameter &layer_; 
};
} 

namespace bmnet {

class CustomizedCaffeLayer : public CaffeLayer { 
public:
   CustomizedCaffeLayer(); 
   ~CustomizedCaffeLayer();
   void setup(TensorOp* op) override {
 ... 
 ...
     TGCustomizedParameter* param = op->mutable_tg_customized_param ();
     param->set_sub_type(layer_name()); 
    }
};
}


```

**CustomizedCaffeLayer::layer_name**

```c++
std::string CustomizedCaffelayer::layer_name() 

```

Pure virtual function, return type of new added CAFFE layer.

**CustomizedCaffeLayer::dump**

```c++
void CustomizedCaffelayer::dump() 

```

Pure virtual function, is used to print information of CAFFE Layer.

**CustomizedCaffeLayer:: setup**

```c++
void CustomizedCaffelayer::setup() 

```

Option. It is used to set sub type of Customized Layer only. Implement by default. If child class will override it, this parent class setup function must be call first.

**CustomizedCaffeLayer::codegen**

Pure virtual function, is used to setup BMNET IR according to LayerParameter of CAFFE Layer. In this function, you should setup output shape and fill parameters to TensorOp.

| Parameter | Type      | Description                                  |
| --------- | --------- | -------------------------------------------- |
| op        | TensorOp* | [Required] pointer to a instance of BMNET IR |

**CustomizedCaffeLayer::add_output_offset**

```c++
void CustomizedCaffelayer::add_output_offset (int offset)

```

Protected member method, should be called when setup output offset of Layer’s top.

| Parameter | Type | Description                               |
| --------- | ---- | ----------------------------------------- |
| offset    | int  | [Required] offset of output, should be 0. |

**CustomizedCaffeLayer::layer_**

```c++
caffe::LayerParameter CustomizedCaffelayer::&layer_ 

```

Protected member variable, which is reference of customized CAFFE layer’s LayerParameter.

**CustomizedTensorFixedInst**

CustomizedTensorFixedInst is abstract class, which is used to implement a Layer to convert BMNET IR into instructions by BMKernel APIs. Please inherit this class and implement all pure virtual functions of it. The CustomizedTensorFixedInst inherits from TensorFixedInst/ TensorInst class. Below are the prototypes of them:

```c++
namespace bmnet {
class TensorFixedInst: public TensorInst { 
public:
  TensorFixedInst() : TensorInst() {} 
  TensorFixedInst(TensorOp &op) : TensorInst(op) {} 
  virtual ~ TensorFixedInst (void);
  void SetCalibrationParameter(
     const LayerCalibrationParameter &calibration_parameter) { 
	m_calibrationParameter = calibration_parameter;
}
  void AddInputCalibrationParameter(
     const LayerCalibrationParameter &calibration_parameter){  
	m_inputCalibrationParameter.push_back(calibration_parameter);
} 
protected:
  LayerCalibrationParameter m_calibrationParameter; 
  std::vector <LayerCalibrationParameter >
     m_inputCalibrationParameter;
};
}


```

```c++
namespace bmnet {
class TensorInst {
public:
  TensorInst();
  virtual ~TensorInst(void);
  virtual std::string inst_name() = 0;
  virtual void dump () = 0;
  virtual void encode () = 0;

protected:
  TensorOp &op_; 
};
}


```

```c++
namespace bmnet {

class CustomizedTensorFixedInst : public TensorFixedInst { 
public:
  CustomizedTensorFixedInst ();
  ~CustomizedTensorFixedInst (); 
protected:
  u64 get_global_neuron_base();
  u64 get_global_weight_base();
}; 
}


```

**CustomizedTensorFixedInst::inst_name**

```c++
std::string CustomizedTensorFixedInst::inst_name()

```

Pure virtual function, return type of customized BMNET IR.

**CustomizedTensorFixedInst::dump**

```c++
void CustomizedTensorFixedInst::dump()

```

Pure virtual function, is used to print information of BMNET IR.

**CustomizedTensorFixedInst::encode**

```c++
void CustomizedTensorFixedInst::encode() 

```

Pure virtual function, is used to convert BMNET IR into instructions using BMKernel APIs.

**CustomizedTensorFixedInst::get_global_neuron_base**

```c++
u64 CustomizedTensorFixedInst::get_global_neuron_base() 

```

Protected member method, return the base address, where the neurons are stored in device memory.

**CustomizedTensorFixedInst::get_global_weight_base**

```
u64 CustomizedTensorFixedInst::get_global_weight_base() 

```

Protected member method, return the base address, where weight is stored in device memory.

**CustomizedTensorFixedInst::op_**

```
TensorOp CustomizedTensorFixedInst::&op_ 

```

Protected member variable, which is reference of BMNET IR.

**TGCustomizedParamter**

TGCustomizedParamter represents a customized BMNET IR’s parameters. It provides member methods to set parameters to or get from it. Below is the prototype:

```c++
namespace bmnet {

class TGCustomizedParameter {
public:
  int i32_param_size();
  int f32_param_size();
  int i32_param(int index);
  float f32_param(int index);
  void add_i32_param(int value);
  void add_f32_param(float value);
};
}


```

**TGCustomizedParamter::i32_param_size**

```c++
void TGCustomizedParamter::i32_param_size()

```

Return the number of int parameters, which stored in TGCustomizedParamter.

**TGCustomizedParamter::f32_param_size**

```c++
void TGCustomizedParamter::f32_param_size() 

```

Return the number of float parameters, which stored in TGCustomizedParamter.

**TGCustomizeParamter::i32_param**

```c++
int TGCustomizedParamter::i32_param(int index) 

```

Return int parameter by index.

| Parameter | Type  | Description                                            |
| --------- | ----- | ------------------------------------------------------ |
| index     | index | [Required] index of int parameter that to be returned. |

**TGCustomizeParamter::f32_param**

```c++
float TGCustomizedParamter::f32_param( int index) 

```

Return int parameter by index.

| Parameter | Type  | Description                                              |
| --------- | ----- | -------------------------------------------------------- |
| index     | index | [Required] index of float parameter that to be returned. |

**TGCustomizeParamter::add_i32_param**

```c++
void TGCustomizedParamter::add_i32_param(int value) 

```

Append a new int parameter to TGCustomizedParamter.

| Parameter | Type | Description                |
| --------- | ---- | -------------------------- |
| value     | int  | [Required]  int parameter. |

**TGCustomizeParamter::add_f32_param**

```c++
void TGCustomizedParamter::add_f32_param(int value)

```

Append a new int parameter to TGCustomizedParamter.

| Parameter | Type  | Description                  |
| --------- | ----- | ---------------------------- |
| value     | float | [Required]  float parameter. |

**TensorShape**

TensorShape represents a shape of tensor. Below is the prototype:

```c++
namespace bmnet {

class TensorShape { 
public:
  void CopyFrom(const TensorShape& from); 
  int dim_size() const;
  int dim(int index);
  void add_dim(int value);
};
}

```

**TensorShape::dim_size**

```c++
void TensorShape::dim_size()

```

Return the number of dims.

**TensorShape::dim**

```c++
int TensorShape::dim(int index) 

```

Return one dim by index.

| Parameter | Type | Description                                   |
| --------- | ---- | --------------------------------------------- |
| Index     | int  | [Required]  index of dim that to be returned. |

**TensorShape::add_dim**

```c++
void TensorShape::add_dim(int value)

```

Append a dim to TensorShape.

| Parameter | Type | Description                         |
| --------- | ---- | ----------------------------------- |
| value     | int  | [Required]  new dim to be appended. |

**TensorShape::CopyFrom**

```c++
void TensorShape::CopyFrom(const TensorShape& from) 

```

Copy from another TensorShape instance.

| Parameter | Type               | Description                              |
| --------- | ------------------ | ---------------------------------------- |
| value     | const TensorShape& | [Required]  source TensorShape instance. |

**CaffeBuilder**

CaffeBuilder is a class, which provides a uniform interface to combine front end/optimizer/back end core code into one, to compile CAFFE neuron network graph into bmodel file. The CaffeBuilder inherits from Builder class, which is a base compiler class. Below are the prototypes of them:

```c++
namespace bmnet { 

class Builder {
public:
  Builder(CHIP_VER ver);
  virtual ~Builder();
  void addCustomizedTensorInst(TensorInst *inst);
  void build(int n, int c, int h, int w, int opt);
  void store_prototxt(const char *dst);
  void store_model(const char *net_name, const char *dst);
};
}


```

```c++
namespace bmnet { 

class CaffeBuilder : public Builder { 
public:
  CaffeBuilder(CHIP_VER ver, const char *modified_proto , const char *caffemodel , const char *weight_bin , const char *in_ctable , const char *out_ctable);
  ~CaffeBuilder();
  void addCustomizedLayer(Layer *layer);
};


```

**CaffeBuilder::CaffeBuilder**

```c++
CaffeBuilder::CaffeBuilder(
CHIP_VER ver ,
const char *modified_proto ,
const char *caffemodel ,
const char *weight_bin ,
const char *in_ctable ,
const char *out_ctable)

```

Constructor function of CaffeBuilder class.

| Parameter      | Type        | Description                                                  |
| -------------- | ----------- | ------------------------------------------------------------ |
| ver            | CHIP_VER    | [Required]  The target chip version. Currently only BM_CHIP_BM1880 isavailable. |
| modified_proto | const char* | [Optional] The modified prototxt file, please refer Chapter 4 to get more detail. |
| caffemodel     | const char* | [Required] The specified caffemode file of network           |
| weight_bin     | const char* | [Optional] The specified weight file of network              |
| in_ctable      | const char* | [Required] The specified calibration table file of network   |
| out_ctable     | const char* | [Required] The specified weight file of network              |

modified_proto are optional parameters, that means you no need to fill all of this parameters. Below combination are valid: 1) caffemodel only; 2) caffemodel, as well as modified_protos

**CaffeBuilder::Builder**

Core member function of CaffeBuilder class, used to compile the network by specifying input shape and optimization level.

| Parameter | Type | Description                 |
| --------- | ---- | --------------------------- |
| n,c,h,w   | int  | [Required]  The input shape |

| opt       | int  | [Optional] The input optimization options. The default value is BM_OPT_LAYER_GROUP_WITH_WEIG |
Below are the values for opt.

| value                        | Description                                                  |
| ---------------------------- | ------------------------------------------------------------ |
| OPT_NONE                     | No optimization                                              |
| BM_OPT_LAYER_GROUP           | Divides layers into clusters to optimize the bandwidth overhead. |
| BM_OPT_LAYER_GROUP_WITH_WEIG | Add additional optimization to reduce the device memory footprint and reshape weight. |

**CaffeBuilder::store_prototxt**

store the optimized network graph as a file.

| Parameter | Type        | Description                   |
| --------- | ----------- | ----------------------------- |
| dst       | const char* | [Required]  File to be stored |

**CaffeBuilder::store_model**

```c++
void CaffeBuilder::store_model(
const char* net_name ,
const char* dst,
onst char* plugin_path=nullptr)

```

Store compiled instructions, weight and other information of the network as a bmodel file.

| Parameter   | Type        | Description                       |
| ----------- | ----------- | --------------------------------- |
| net_name    | const char* | [Required]  the network name.     |
| dst         | const char* | [Required]  File to store bmodel. |
| Plugin_path | const char* | [Required]  cpu op plugins.       |

**CaffeBuilder::addCustomizedLayer**

```c++
void CaffeBuilder::addCustomizedLayer( Layer* layer)

```

Register a new added customized layer, which used to convert CAFFE layer into BMNet IR (Intermediate representation).

| Parameter | Type   | Description                                    |
| --------- | ------ | ---------------------------------------------- |
| Layer     | Layer* | [Required]  pointer to instance of Class Layer |

**CaffeBuilder::addCustomizedTensorInst**

```c++
void CaffeBuilder::addCustomizedTensorInst(TensorInst* inst) 

```

Register a new added customized TensorInst (Tensor Instruction), which used to convert BMNet IR into instructions.

| Parameter | Type        | Description                                    |
| --------- | ----------- | ---------------------------------------------- |
| inst      | TensorInst* | [Required]  pointer to instance of Class Layer |



------

<div STYLE="page-break-after: always;"></div>



# SUPPORT

## User Forum

There is an user forum for developers of the Bitmain Neural Network SDK, NNS and EDB to discuss ideas and seek troubleshooting help.

You can visit the forum here (<https://developer.sophon.ai/forum/index.html>)    



## EXAMPLES

### Face detection and recognition



![img](https://developer-assets.sophon.cn/sophon-developer-prod/editor/19/05/07/20/5cd17ebb82bd5.png)

FDFR Demo

Code：

https://github.com/BM1880-BIRD/bm1880-ai-demo-program/tree/master/fdfr

```c++
$ git clone https://github.com/BM1880-BIRD/bm1880-ai-demo-program.git

```



> ```
> Please follow the readme file to build the demo
> 
> ```





### Object classification

![img](https://developer-assets.sophon.cn/sophon-developer-prod/editor/19/05/07/21/5cd1846dbbd2d.jpg)

Object Classification

Code：

https://github.com/BM1880-BIRD/bm1880-ai-demo-program

```
$ git clone https://github.com/BM1880-BIRD/bm1880-ai-demo-program.git

```




