# Hardware
Raspberry Pi 4 Modell B 4 GB, ARM-Cortex-A72 4 x, 1,50 GHz, 4 GB RAM, WLAN-ac, Bluetooth 5, LAN, 4 x USB, 2 x Micro-HDMI.

![raspberry](images/raspberry.jpg)

Intel® Neural Compute Stick 2 Processor: Intel Movidius Myriad X Vision Processing Unit (VPU).

![ncs2](images/intel_ncs2.png)

Longruner for Raspberry Pi 4 Camera Kamera Module Automatic IR-Cut Switching Day/Night Vision Video Module Adjustable Focus 5MP OV5647 Sensor 1080p HD Webcam for Raspberry Pi B/B+/A+/4/3/2/1 LC26.

![](images/longruner.jpg)

Bruphny Case for Raspberry Pi 4 including 5V 3A USB-C power supply, 4 × head sink and cooling fan.

![](images/bruphny_case.jpg)

Perixx PERIDUO-212 DE, Mini keyboard and mouse set, USB-cabel.

![](images/periduo_keyboard_mouse.jpg)

5 Zoll HDMI Touchscreen Monitor - 800 x 480 HD-LCD-screen. 

![](images/display.jpg)

The assembled Raspberry hardware looks like that:

![](images/alltogether.jpg)

Open issues:
* The display needs a separate power supply or an usb hup is required as the NCS2 blockes one of the 4 USB ports of the Raspberry.
* The camera needs a case and a mount
* For the OS a 32GB microSDHC is sufficient

# Software
## Setting up the Raspberry and install the OS
### to start
Follow this tutorial, it works smoothly. [Setting up the Raspberry and install the OS](https://projects.raspberrypi.org/en/projects/raspberry-pi-setting-up)

### Update and prepare to build

`sudo apt update && sudo apt upgrade -y`

`sudo apt install build-essential`

### Configure python 3 as default
`sudo update-alternatives --install /usr/bin/python python /usr/bin/python2.7 1`

`sudo update-alternatives --install /usr/bin/python python /usr/bin/python3.7m 2`

choose the 3.7 version as default

`sudo update-alternatives --config python`

verify 

`python --version `

### Install missing python packages

`pip3 install pyyaml`

### Setup SSH to allow exchange with other Computers (WinScp)
enable ssh

`sudo apt-get install ssh`

`sudo /etc/init.d/ssh start`

`sudo update-rc.d ssh default`

enable the ssh server in sudo raspi-config->Interfacing options->SSH 


## Install Openvino Toolkit on the Raspberry
Follow this tutorial, there are many (outdated) others but you might end up in a messed up opencv environment.
[Install Openvino Toolkit on the Raspberry](https://docs.openvinotoolkit.org/latest/_docs_install_guides_installing_openvino_raspbian.html)

## Install Openvino Modelzoo Demos
Download it:

`mkdir ~/openvino_modelzoo && ~/openvino_modelzoo`

`git clone https://github.com/opencv/open_model_zoo.git`

`cd open_model_zoo/demos`

### Build openvino modelzoo
add -DCMAKE_CXX_FLAGS="-march=armv7-a" to the cmake call in build_demos.sh.
look then like: `cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_FLAGS="-march=armv7-a" $DEMOS_PATH`

`./build_demos.sh`

demos are build in the dir ~/omz_demos_build/armv7l/Release

`cd ~/omz_demos_build/armv7l/Release`

`./interactive_face_detection_demo -d MYRIAD -i cam -m ~/models/face-detection-retail-0004.xm`

# Short summary to train, convert, deploy and test a yolov3 tiny model on a RASPBERRY
### Prepare darknet conform train / test ground truth files
create a names.txt containing yourClassesCount class names.
create a ground truth text file each per image and train.txt containing the list of images for the training, test.txt for the list of test images.
For the german traffic sign benchmark dataset this 
can be done using code https://github.com/angeligareta/Datasets2Darknet 
but modify the code to support the classes in your model.

### Prepare darknet conform config files
copy cfg/coco.data to cfg/yourdataset.data and change pathes and classes
copy cfg/yolov3-tiny.cfg to cfg/yolov3-tiny-yourdataset-train.cfg and cfg/yolov3-tiny-yourdataset-test.cfg
change batch sizes for train f.ex.64 and subsections to 16, classes to yourClassesCount, for test batchsize 1 and subsections 1.

in the cfg files change filters before the yolo layer to adapt to yourClassesCount classes
change [filters=255] to filters=(yourClassesCount + 5)x3 in the 3 [convolutional] before each [yolo] layer 
`filters=XXX`

### Use darknet to train and test the model
Great source of information at https://github.com/AlexeyAB/darknet#how-to-train-to-detect-your-custom-objects.
Before the build set the GPU flag and the CUDNN flag in the Makefile if you have one.

`cd ~;git clone https://github.com/AlexeyAB/darknet;cd darknet;make`

`./darknet detector train cfg/yourdataset.data cfg/yolov3-tiny-yourdataset-train.cfg -map`
`./darknet detector valid cfg/yourdataset.data cfg/yolov3-tiny-yourdataset-test.cfg yolov3-tiny-yourdataset-train_best.weights`

#### Change darknet.c to not use the hard coded cfg/coco.data but an additional parameter and compile the app

`./darknet detect cfg/yourdataset.data valid cfg/yolov3-tiny-yourdataset-test.cfg yolov3-tiny-yourdataset-train_best.weights image.jpg`

### Use tensorflow-yolo-v3 to convert a pretrained model to tensorflow graph
#### dont forget NHWC, othervise you get an error when using the openvino model optimizer
works with tensorflow version 1.14 but not with tensorflow 2.0 if I remember correctly.

`cd ~;git clone https://github.com/mystic123/tensorflow-yolo-v3;cd tensorflow-yolo-v3`

`python ./convert_weights_pb.py --class_names yourdataset/names.txt --weights_file yolov3-tiny-yourdataset-train_best.weights --tiny --output_graph yolov3-tiny-yourdataset-train_best.graph --data_format NHWC`

### Use openvino model optimizer to create the IR model

create your own extension file 

`cp /opt/intel/openvino/deployment_tools/model_optimizer/extensions/front/tf/yolo_v3_tiny.json yolo_v3_tiny-yourdataset.json`

change in yolo_v3_tiny-yourdataset.json classes to yourClassesCount.

`python /opt/intel/openvino/deployment_tools/model_optimizer/mo.py --input_model yolov3-tiny-yourdataset-train_best.graph --log_level=ERROR --reverse_input_channels --tensorflow_use_custom_operations_config yolo_v3_tiny-yourdataset.json --framework tf -b 1`

to test the model you can use the demo object_detection_demo_yolov3_async

`./object_detection_demo_yolov3_async -i testvideo -m yolov3-tiny-trafficsign-yourdataset_best.xml`
