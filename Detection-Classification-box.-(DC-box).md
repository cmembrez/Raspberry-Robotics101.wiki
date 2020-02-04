The Detection Classification Box should take a picture of an object, e.g. Leaf, herbs, with a Raspberry Picamera, and the model should recognize the correct name, e.g. Basil, birch, chives ...

**Initiator**: @Thomas

**Participants** (_please update!_): @Anna, @Sarah Majors, @Boris, @S.Bockmann, @Cedric_swiss

**List of tasks**: from the Github's menu [Projects](https://github.com/cmembrez/Raspberry-Robotics101/projects/2)

**Discussion**: on Slack!

**Google Drive**: [Shared Folder](https://drive.google.com/open?id=1wUgWwVYkGkXe6_noGpI24l3Pv4C3Z5RM)

***
_Instructables - Contest_: https://www.instructables.com/contest/raspi2020/

_Deadline: received by Sponsor by no later than 11:59 p.m. PT on March 2 2020/ 7:59am GMT on March 3 2020_

_Overview; Object of the Contest. The object of the Contest is to create an Instructables project that includes the use of a Raspberry Pi [...].

_Judging. All entries that are in compliance with all terms and conditions of these Rules will be judged on the basis of the following criteria (the "Criteria"):_
* _clarity_
* _ingenuity_
* _creativity_
* _quality of presentation_
* _execution of the Instructable_

[How it works](https://www.instructables.com/create/), 
[How to Write an Instructable Class](https://www.instructables.com/class/How-to-Write-an-Instructable-Class/)

***
### Dataset:
1) There are many options on the web with pictures of leaves, fruits ...
e.g. http://leafsnap.com/dataset/ If you use them be aware of copyright.
2) If you want to build your own dataset the DC-Box could be a good option.
Creating a dataset might be good practice, but is not required to implement the model on the edge.

### Pytorch Classifier
from Anna: https://colab.research.google.com/drive/1r8O4KcaGjfv769JONBu5Afkl4zIUjIK_?usp=drive_open
* The last accuracy was 94% after 10 epochs and the loss is still decreasing, so we definitely can get a better result. 
* Next step: convert it to ONNX (<- need volunteer?)
