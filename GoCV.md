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