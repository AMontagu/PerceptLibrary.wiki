# Recognizer

## Class Overview

Recognizer class allow the developpeur to recognize a face of someone who already have enregistred is face in a folder in a picture or a video. With the class you can also add image to the current recognizer environment and save the image for recognize the people next time. All the face image stored is associated with a label (int) and a name (string).


## Public Constructors

* **Recognizer();**

Initialize a new instance of Recognizer class. Set the heigh and the width that the image in the current trainning will use.

## Public Methods

* **void addFrameToCurrentTraining(cv::Mat frame, int label, std::string faceName);**
* **void addFrameToCurrentTrainingAndSave(cv::Mat frame, int label, std::string faceName, std::string fileName, std::string folderName = "face/");**
* **void askForAddImageToCurrentTrainingAndSave(cv::Mat noRecognizedFace);**

* **double recognize(cv::Mat faceToRecognize);**
* **void train();**

* **void readCsv(const std::string& filename, char separator = ';');**
* **void saveCsv(std::string fileName = "customFaceCsv.txt");**
* **void saveImg(std::string folderName, std::string nameOfFile, cv::Mat faceToSave);**
* **cv::Mat processFrame(cv::Mat frameToProcess);**


* **bool isTrained();**
* **int getFrameWidth();**
* **int getFrameHeight();**
* **cv::Size getFrameSize();**
* **double getLastConfidence();**
* **int getLabelFrameSize();**
* **int getTrainingFramesSize();**
* **int getNumberOfFaceSauvegarded();**
* **void printConf();**
* **cv::Ptr<cv::face::FaceRecognizer> getModel();**

* **bool imageExist(const std::string name, const std::string folderName = "face/");**
* **void createDirectory(std::string folderName);**


## Samples



## How To Personnalize