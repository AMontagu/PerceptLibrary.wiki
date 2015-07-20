# Voice

## Class Overview

The Voice class is a class based on pocketSphinx library for some vocal recognition. This allow you to use you voice for execute some software action.

## Public Constructors

* **Voice();**

The more simple constructor. All the config variable are pre-written. Use my roboticModel language model and the french hmm (stored in data/modelPocketSphinx/roboticModel) and the config of my windows microphone

* **Voice(const char* hmm, const char* lm, const char* dict, const char* samprate, const char* nfft);**

Constructor that allow you to use your own hmm and language model for vocal recoginition.

* **Voice(const char* hmm, const char* lm, const char* dict, const char* samprate, const char* nfft, const char* pathToDirForData);**

Constructor that allow you to use your own hmm and language model for vocal recoginition and to store your vocal recording in a specified folder. usefull for check in which samprate your microphone work.


## Public Methods

* **void recognizeFromMicrophone();**



* **const char * recognizeFromMicrophoneWhileTime(int timeToWait);**



* **const char * recognizeFromFile(char *fname);**





## Sample



## How to personnalize