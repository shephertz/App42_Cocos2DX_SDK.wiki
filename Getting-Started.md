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

![App42 Cocos2dx iOS](https://github.com/shephertz/AppWarpDeveloper/blob/master/App42/HeaderSearchPath.png?raw=true)

You also need to add library search path as follows:

    -Select your project under PROJECT heading and search for Library Search Path 
    
    -Double click on the value of Library Search Path
    
    -Click on "+" button on the bottom left cornor of the popup appeared 
    
    -Add this: "$(SRCROOT)/../cocos2d/external/curl/prebuilt/ios"
    
__The Library Search path should look like this__


![App42 Cocos2dx iOS](https://github.com/shephertz/AppWarpDeveloper/blob/master/App42/LibrarySearchPath.png?raw=true)
  
Now select your project under Targets section and add $(inherited) to Library Search Path under build settings:

__The Library Search path should look like this__


![App42 Cocos2dx iOS](https://github.com/shephertz/AppWarpDeveloper/blob/master/App42/TargetLibSerachPath.png?raw=true)

After that, add "-lcurl" to Other Linker Flags under build settings:

__The Other Linker Flags should look like this__


![App42 Cocos2dx iOS](https://github.com/shephertz/AppWarpDeveloper/blob/master/App42/LinkersFlag.png?raw=true)

* Build

## Android

* Download the contents of this repo

* Extract and add the SDK folder next to your Classes folder. The directory structure should look like this

![App42 Cocos2dx iOS](https://raw.githubusercontent.com/shephertz/AppWarpDeveloper/master/App42/App42Cocos2dxProjectFolderStructure.png)

* Edit proj.android\jni\Android.mk file
* Add $(call import-module,curl/prebuilt/android) to Android.mk file if you are using cocos V3.X or above for enabling cURL support.


Add App42 source file paths so that they can be built. For example:

```
LOCAL_SRC_FILES := hellocpp/main.cpp \
                   ../../Classes/AppDelegate.cpp \
                   ../../Classes/HelloWorldScene.cpp \
                   ../../App42/App42HTTP/App42HttpClient.cpp \
                   ../../App42/AvatarService/App42AvatarResponse.cpp \
                   ../../App42/AvatarService/AvatarService.cpp \
                   ../../App42/BuddyService/App42BuddyResponse.cpp \
                   ../../App42/BuddyService/BuddyService.cpp \
                   ../../App42/cJSON/cJSON.cpp \
                   ../../App42/Common/ACL.cpp \
                   ../../App42/Common/App42API.cpp \
                   ../../App42/Common/App42GeoPoint.cpp \
                   ../../App42/Common/App42Object.cpp \
                   ../../App42/Common/App42Response.cpp \
                   ../../App42/Common/App42Service.cpp \
                   ../../App42/Common/App42Exception.cpp \
                   ../../App42/Common/JSONDocument.cpp \
                   ../../App42/Common/MetaResponse.cpp \
                   ../../App42/Crypto/app42base64.cpp \
                   ../../App42/Crypto/HMAC_SHA1.cpp \
                   ../../App42/Crypto/SHA1.cpp \
                   ../../App42/Crypto/urlencode.cpp \
                   ../../App42/CustomCodeService/App42CustomCodeResponse.cpp \
                   ../../App42/CustomCodeService/CustomCodeService.cpp \
                   ../../App42/EmailService/App42EmailResponse.cpp \
                   ../../App42/EmailService/EmailService.cpp \
                   ../../App42/GameService/App42GameResponse.cpp \
                   ../../App42/GameService/App42RewardResponse.cpp \
                   ../../App42/GameService/App42Score.cpp \
                   ../../App42/GameService/GameService.cpp \
                   ../../App42/GameService/RewardService.cpp \
                   ../../App42/GameService/ScoreBoardService.cpp \
                   ../../App42/GameService/ScoreService.cpp \
                   ../../App42/PushNotificationService/App42PushNotificationResponse.cpp \
                   ../../App42/PushNotificationService/PushNotificationService.cpp \
                   ../../App42/SessionService/App42SessionResponse.cpp \
                   ../../App42/SessionService/SessionService.cpp \
                   ../../App42/SocialService/App42FacebookProfile.cpp \
                   ../../App42/SocialService/App42Friend.cpp \
                   ../../App42/SocialService/App42PublicProfile.cpp \
                   ../../App42/SocialService/App42Social.cpp \
                   ../../App42/SocialService/App42SocialResponse.cpp \
                   ../../App42/SocialService/SocialService.cpp \
                   ../../App42/StorageService/App42StorageResponse.cpp \
                   ../../App42/StorageService/Query.cpp \
                   ../../App42/StorageService/QueryBuilder.cpp \
                   ../../App42/StorageService/StorageService.cpp \
                   ../../App42/TimerService/App42TimerResponse.cpp \
                   ../../App42/TimerService/TimerService.cpp \
                   ../../App42/UploadService/App42UploadResponse.cpp \
                   ../../App42/UploadService/UploadService.cpp \
                   ../../App42/UserService/App42UserResponse.cpp \
                   ../../App42/UserService/UserService.cpp \
                   ../../App42/GeoService/GeoService.cpp \
                   ../../App42/GeoService/App42GeoResponse.cpp
```

Add App42 source file folder so they can be detected by Compiler. For Example :

```
LOCAL_C_INCLUDES := $(LOCAL_PATH)/../../Classes \
                    $(LOCAL_PATH)/../../App42/App42HTTP \
                    $(LOCAL_PATH)/../../App42/AvatarService \
                    $(LOCAL_PATH)/../../App42/BuddyService \
                    $(LOCAL_PATH)/../../App42/cJSON \
                    $(LOCAL_PATH)/../../App42/Common \
                    $(LOCAL_PATH)/../../App42/Crypto \
                    $(LOCAL_PATH)/../../App42/CustomCodeService \
                    $(LOCAL_PATH)/../../App42/EmailService \
                    $(LOCAL_PATH)/../../App42/GameService \
                    $(LOCAL_PATH)/../../App42/PushNotificationService \
                    $(LOCAL_PATH)/../../App42/SessionService \
                    $(LOCAL_PATH)/../../App42/SocialService \
                    $(LOCAL_PATH)/../../App42/StorageService \
                    $(LOCAL_PATH)/../../App42/TimerService \
                    $(LOCAL_PATH)/../../App42/UploadService \
                    $(LOCAL_PATH)/../../App42/UserService \
                    $(LOCAL_PATH)/../../App42/Util \
                    $(LOCAL_PATH)/../../App42/GeoService
```

* Build the native code

* Add the following to your manifest file if not added already

```
<uses-permission android:name="android.permission.INTERNET" />
```

* Run your Android application