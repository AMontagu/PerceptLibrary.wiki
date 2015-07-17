# Video

## Class Overview

Video class allow the developpeur to launch a windows which stream a video flux. It can also on this stream detect the visage, smile and eyes. Some bonus functions exist likes a face tracker for know which side of the windows the bigger face is detected or an other who return sentences who saids if the face detected are smiling.
 

## Public Constructors
* **Video();**

Initialize a new instance of Video with any camera found.

* **Video(int numberCam);**

Initialize a new instance of Video with the number of the device what we would use.

## Public Methods
* **void startAllDetect();**

Start the detection of faces, eyes and smiles in the video stream. start() function need to be in execution.

* **void stopAllDetect();**

Stop all the detection running in the video stream.

* **void startFaceDetect();**

Start the detection of faces in the video stream. start() function need to be in execution.

* **void stopFaceDetect();**

Stop the face detection running in the video stream.

* **void startSmileDetect();**

Start the detection of smiles in the video stream. start() function need to be in execution.

* **void stopSmileDetect();**

Stop the smile detection running in the video stream.

* **void startEyeDetect();**

Start the detection of eyes in the video stream. start() function need to be in execution.

* **void stopEyeDetect();**

Stop the Eye detection running in the video stream.

* **void startCustomDetect(cv::CascadeClassifier& cascade, int precision);**

Start the detection of custom object in the video stream. start() function need to be in execution.

* **void stopCustomDetect();**

Stop the custom object detection running in the video stream.

* **int start();**
* **int faceDetect(cv::Mat& img);**
* **int eyeDetect(cv::Mat& img, cv::Mat& principalFrame, int width, int height);**
* **int smileDetect(cv::Mat& img, cv::Mat& principalFrame, int width, int height);**
* **int customDetect(cv::Mat& img);**
* **void draw(cv::Rect rectangle, cv::Mat &img, cv::Scalar color);**
* **int getFaceNumber();**
* **int getSmileNumber();**
* **int getEyeNumber();**
* **int getObjectNumber();**
* **std::vector<bool> getVectorSmiling();**
* **int faceTracking(cv::Rect faceToTrack, cv::Mat& frame);**
* **int getTracking();**
* **void printVectorSmilingData();**

## Samples

## How To Personnalize