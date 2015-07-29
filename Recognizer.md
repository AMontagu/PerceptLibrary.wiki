# Recognizer

* [Class Overview](#class-overview)
* [Public Constructors](#public-constructors)
* [Public Methods](#public-methods)
* [Sample](#sample)
* [How To Personnalize](#how-to-personnalize)

## Class Overview

Recognizer class allow the developpeur to recognize a face of someone who already have enregistred is face in a folder in a picture or a video. With the class you can also add image to the current recognizer environment and save the image for recognize the people next time. All the face image stored is associated with a label (int) and a name (string).


## Public Constructors

* **Recognizer();**

Initialize a new instance of Recognizer class. Set the heigh and the width that the image in the current trainning will use.

## Public Methods

* **void addFrameToCurrentTraining(cv::Mat frame, int label, std::string faceName);**

This function is the first step for recognition. It will add the frame passed in parameter to the current training space for adding it for the next model training and the next recognition.

* **void addFrameToCurrentTrainingAndSave(cv::Mat frame, int label, std::string faceName, std::string fileName, std::string folderName = "face/");**

This function is the first step for recognition and for building a important database of face. It will add the frame passed in parameter to the current training space for adding it for the next model training and the next recognition and it will save the frame like an image in the specified folder with the specified name in the parameters.

* **void askForAddImageToCurrentTrainingAndSave(cv::Mat noRecognizedFace);**

Usefull function that ask the user if he want to add the frame in parameter to the current training and the database and if the answer is yes it will call addFrameToCurrentTrainingAndSave().

* **double recognize(cv::Mat faceToRecognize);**

Main function of the class. Recognize() will print the name and the label of the person who looks the most like the picture passed in parameter. The function return the confidence of the recognize process. If he is high you can call askForAddImageToCurrentTrainingAndSave() for add a new people to the database.

* **void train();**

Train the current model. That is used for transform image in data associate to a label for the next comparaison with an image.

* **void readCsv(const std::string& filename, char separator = ';');**

Load the data into a CSV into the vector of the current training space. Image are stocked like path. When we read the CSV file we will read line by line the data. Anf for each line take all the character until ";". For the first string it's a path so we load the image at this path and add it to the current vector for training. We do the same for the second (label) and the third (name) but directly.

* **void saveCsv(std::string fileName = "customFaceCsv.txt");**

Take the value of the path of the frame, the label and the name associated to a frame stored in the current training vector and save them in a single line separated with ";".

* **void saveImg(std::string folderName, std::string nameOfFile, cv::Mat faceToSave);**

Save a frame passed in parameter to the specified folder in the IMG_DIR defined in Constantes.h with the name passed in parameter. If the folder doesn't exist it will be created. 

* **cv::Mat processFrame(cv::Mat frameToProcess);**

Rezize and change the color of a frame if needed for use regularized variables for the comparaison of two images.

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


## Sample



## How To Personnalize