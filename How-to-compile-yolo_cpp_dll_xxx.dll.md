Clone or download [AlexeyAB/darknet](https://github.com/AlexeyAB/darknet) and install all the requirements under the `How to compile for Linux/Windows` steps.  
Then open `build\darknet\yolo_cpp_dll.sln` or `build\darknet\yolo_cpp_dll_no_gpu.sln` and follow the below steps for your platform.

## Extra steps for Windows
Right click on project -> Properties -> C/C++ -> Preprocessor -> Preprocessor Definitions, add `OPENCV` and `CUDNN`.