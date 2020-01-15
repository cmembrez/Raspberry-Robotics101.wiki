
### Pytorch and Torchvision Installation

Go to : https://github.com/nmilosev/pytorch-arm-builds   
Download the wheels for Pytorch and Torchvision (ARMv7 for Pi 3, Aarch64 for Pi 4).    
Install dependencies if needed.

`pip3 install <path of the wheels>`

### Download Pytorch/examples on Github
https://github.com/pytorch/examples

Go to examples/fast_neural_style and run "download_saved_models.py"

### Run it!

`python neural_style.py eval --content-image </path/to/content/image> --model </path/to/saved/model> --output-image </path/to/output/image> --cuda 0`

That's all, folks! Enjoy!

### Todo

* Get image from Pi camera
* Modify args (choice image/Pi camera)
* Test NCS
* ...
