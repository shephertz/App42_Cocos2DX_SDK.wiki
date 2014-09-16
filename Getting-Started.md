# Getting Started

## iOS

* Download the contents of this repo.
* Extract the contents and add (drag n drop) the App42_Cocos2DX_x.x_SDK folder to your xcode project.
* Your Xcode structure should look something like this

![App42 Cocos2dx iOS] (https://raw.githubusercontent.com/shephertz/AppWarpDeveloper/master/App42/XcodeLeftPane1.png)

* Now add path for curl as follows:

  
    -Open Xcode project 
    
    -Click on project name in the left pane 
    
    -Select your project under PROJECT heading and search for Header Search Path 
    
    -Double click on the value of Header Search Path
    
    -Click on "+" button on the bottom left corner of the popup appeared 
    
    -Add this: "$(SRCROOT)/../cocos2d/external/curl/include/ios"

__The Header Search path should look like this__


![App42 Cocos2dx iOS](https://raw.githubusercontent.com/shephertz/AppWarpDeveloper/master/Cocos2dX/SetCurlPath.png)


* Build
