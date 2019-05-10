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
> 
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
> 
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

