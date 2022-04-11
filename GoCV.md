# GoCV

## Setup

GoCV branch required

[OpenCV classifier training](https://docs.opencv.org/3.4/dc/d88/tutorial_traincascade.html)

Install OpenCV or follow [GoCV](https://gocv.io/computer-vision/)'s instructions for installation.

One thing to note is that I had to go into ```$GOPATH/pkg/mod/gocv.io/x/gocv``` to ```make install```.

After installation, there is a .env file that you can enable to test GoCV.  The test creates a new Mat or image and a new classifier, and shows you how to pass this into a function-it doesn't go any further than that.

|flags      |options      |descritption     |
|-----------|-------------|-----------------|
|GOCV_ACTIVE|true or false|Enables GOCV test|

## Location

The files are located in ```internal/opencv```.

## CNN Algorithm

We used [YOLOv5s6](https://github.com/ultralytics/yolov5) to create our network model and exported that to an ONNX.  The ONNX file is then placed into a folder called "assets" in the working directory.

We chose YOLOv5s6 since it has a lot of documentation and s is the largest file size Github would allow us to push.