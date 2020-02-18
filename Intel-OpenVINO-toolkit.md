The Intel OpenVINO toolkit (https://software.intel.com/en-us/openvino-toolkit) is the main toolkit that we have used in our Udacity course.

# Getting started
OpenVINO, short for Open Visual Inferencing and Neural network Optimization, is a toolkit that can be used to develop and deploy vision-oriented solutions on Intel platforms on the cloud or the edge.

* official YouTube channel: https://www.youtube.com/channel/UCkN8KINLvP1rMkL4trkNgTg
* Installation for Raspbian: Install OpenVINO™ toolkit for Raspbian* OS
* Documentation's official page: http://docs.openvinotoolkit.org/2019_R2/index.html

# Deep Learning Deployment toolkit
This is part of the OpenVINO toolkit.

[[https://docs.openvinotoolkit.org/latest/workflow_steps.png|alt=workflowSteps]]

# Main Tips&Tricks
_CMake Error: The source directory "/opt/intel/openvino/deployment_tools/inference_engine/samples" does not appear to contain CMakeLists.txt._

This error may occur during the install of OpenVINO, following official steps (Build and Run Object Detection Sample
, point 2.Build the Object Detection Sample") if the folder provided to the "cmake" command does not contain the CMakeLists.txt. 
With the version l_openvino_toolkit_runtime_raspbian_p_2020.1.023.tgz, the CMakeLists.txt was in a sub-folder: e.g. "/...inference_engine/samples/cpp".