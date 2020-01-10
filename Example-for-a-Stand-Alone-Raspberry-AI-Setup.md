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

### install missing python packages

`pip3 install pyyaml`

### Steup SSH to allow excahnge with other Computers (WinScp)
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
