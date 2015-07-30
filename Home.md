

Welcome to the RobotLabLibrary wiki!

Here we are to talk more about the RobotLabLibrary and how to use it. For the moment only source are available and you will need to include directly the project or the file in your project. Soon a .lib will be available

# How to install it

First you need to install on your computer OpenCV and PocketSphinx\PocketBase.   

### Windows
To do that follow this instructions for openCV : 


* [http://docs.opencv.org/doc/tutorials/introduction/windows_install/windows_install.html](http://docs.opencv.org/doc/tutorials/introduction/windows_install/windows_install.html)
* [https://www.youtube.com/watch?v=EcFtefHEEII](https://www.youtube.com/watch?v=EcFtefHEEII) (if you prefere a simple tutorial)

And this instruction for pocketSphinx and pocketBase : 

* [http://cmusphinx.sourceforge.net/wiki/download](http://cmusphinx.sourceforge.net/wiki/download)(You just need to download the source and uncompressed them. For use them after I recommend you to save them near to a root folder)

The next and final step is to configure your visual project.
Open the robotLab project and add your path to opencv and pocketSphinx : 

In C/C++ -> General -> Other include repertories :  

< pocketsphinx_dir >\include;

< sphinxbase_dir >\include\win32;

< sphinxbase_dir >\include;

< opencv_dir >\build\include;


In Link Editors -> General -> Additional library directories : 

< pocketsphinx_dir >\bin\Debug;

< opencv_dir >\build\x86\vc12\lib;

(In debug mode) In Link Editors -> Entry -> additional dependencies : 

opencv_world300d.lib;opencv_ts300d.lib;%(AdditionalDependencies);sphinxbase.lib;pocketsphinx.lib

(In release mode ) In Link Editors -> Entry -> additional dependencies : 

opencv_world300.lib;opencv_ts300.lib;%(AdditionalDependencies);sphinxbase.lib;pocketsphinx.lib

Now uncomment the sample program in main.cpp that you want to launch and build !


### Troubleshooting : 

if you have this error : Can't launch the program because it miss *.dll on your computer.
be sur in In Link Editors -> Entry -> additional dependencies you have all the dependencies and in Debug and Release mode.

--------------------------------------------

