# Video

## Class Overview

Video class allow the developpeur to launch a windows which stream a video flux. It can also on this stream detect the visage, smile and eyes. Some bonus functions exist likes a face tracker for know which side of the windows the bigger face is detected or an other who return sentences who saids if the face detected are smiling.
All the video analyze is based on OpenCV 3.0 open source library.
 

## Public Constructors
* **Video();**

Initialize a new instance of Video with any camera found.

* **Video(int numberCam);**

Initialize a new instance of Video with the number of the device what we would use.

## Public Methods
* **int start();**

Start to get frame from the camera and print them in a windows. If some detection is activated start() will print the circle or the rectangle around the detected object. It need to be launched in threads.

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

* **int faceDetect(cv::Mat& img);**

Analize a frame and try to find a face on it. If facedetect() find a face it will store the face into a classe variable that start() function will use for print circle or rectangle around.

* **int eyeDetect(cv::Mat& img, cv::Mat& principalFrame, int width, int height);**

Analize a face frame and try to find eyes on it. If eyeDetect() find eyes it will store the face into a classe variable that start() function will use for print circle or rectangle around.

* **int smileDetect(cv::Mat& img, cv::Mat& principalFrame, int width, int height);**

Analize a face frame and try to find smile on it. If eyeDetect() find a smile it will store the face into a classe variable that start() function will use for print circle or rectangle around.

* **int customDetect(cv::Mat& img);**

Analize a frame and try to find an object like the haarcascade that the user give to compare in startCustomdetect() funtcion. If customDetect() find a face it will store the custom obbject into a classe variable that start() function will use for print circle or rectangle around.

* **void draw(cv::Rect rectangle, cv::Mat &img, cv::Scalar color);**

Draw a circle or a rectangle at the rectangle variable position with the color variable on the img frame.

* **int getFaceNumber();**

Return the number of face detected in the current frame.

* **int getSmileNumber();**

Return the number of smile detected in the current frame.

* **int getEyeNumber();**

Return the number of eyes detected in the current frame.

* **int getObjectNumber();**

Return the number of custom object detected in the current frame.

* **std::vector<bool> getVectorSmiling();**

Return a booleen vector. The size of a vector is the number of detected face and the value is true is the face is smiling and false otherwise.

* **void printVectorSmilingData();**

Print to the console whiche face are smiling or not.

* **int faceTracking(cv::Rect faceToTrack, cv::Mat& frame);**

Return 1 if the face is on the right side of the windows, 2 if it is on the left and 0 if it is on the cente.
* **int getTracking();**

Get the value returned by faceTracking.


## Samples

## How To Personnalize