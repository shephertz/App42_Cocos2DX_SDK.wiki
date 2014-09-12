##Migration Notes:
### Release Version: 1.7
To make the SDK compatible with windows platform, we have changed the way of providing response callback in every API.

**New Version Code Snippet for .h file**
```
//TestPushNotificationService.h
#include "App42API.h"

// Your Callback Class must inherit "App42CallBack" in order to define callbacks
class TestPushNotificationService : public cocos2d::Layer, public App42CallBack
{
   void registerDeviceToken(Ref *sender);

   //Callback method declaration
   void onPushRequestCompleted(void *response);
};
```

__New Version Code Snippet .cpp file__
```
//TestPushNotificationService.cpp

void TestPushNotificationService::registerDeviceToken(Ref *sender)
{
    //App42API::setIsTraceEnabled(true);
    PushNotificationService *pushService = App42API::BuildPushNotificationService();
    printf("DeviceToken=%s",deviceToken.c_str());
    pushService->RegisterDeviceToken(deviceToken.c_str(), userName.c_str(), APP42_IOS, app42callback(TestPushNotificationService::onPushRequestCompleted, this));
}
//Callback method definition
void TestPushNotificationService::onPushRequestCompleted(void *response)
{
    App42PushNotificationResponse *pushResponse = (App42PushNotificationResponse*)response;
    printf("\ncode=%d",pushResponse->getCode());
    printf("\nResponse Body=%s",pushResponse->getBody().c_str());
    if (pushResponse->isSuccess)
    {
        for(std::vector<App42PushNotification>::iterator it = pushResponse->notifications.begin(); it != pushResponse->notifications.end(); ++it)
        {
            printf("\n UserName=%s",it->userName.c_str());
            printf("\n Message=%s\n",it->message.c_str());
            
            for(std::vector<App42Channel>::iterator channel = it->channelArray.begin(); channel != it->channelArray.end(); ++channel)
            {
                printf("\n Channel Name=%s",channel->channelName.c_str());
                printf("\n Description=%s\n",channel->description.c_str());
            }
        }
    }
    else
    {
        printf("\nerrordetails:%s",pushResponse->errorDetails.c_str());
        printf("\nerrorMessage:%s",pushResponse->errorMessage.c_str());
        printf("\nappErrorCode:%d",pushResponse->appErrorCode);
        printf("\nhttpErrorCode:%d",pushResponse->httpErrorCode);
    }
}
```

### Release Version: 1.3
The way of providing response callback in every API is changed in this release.

**Previous Version Code Snippet for .h file**

```
//TestPushNotificationService.h

class TestPushNotificationService : public cocos2d::Layer
{
   void onPushRequestCompleted(cocos2d::Node *sender, void *response)
};
```
**New Version Code Snippet for .h file**
```
//TestPushNotificationService.h
#include "App42API.h"

// Your Callback Class must inherit "App42CallBack" in order to define callbacks
class TestPushNotificationService : public cocos2d::Layer, public App42CallBack
{
   void registerDeviceToken(Ref *sender);

   //Callback method declaration
   void onPushRequestCompleted(App42CallBack *sender, void *response);
};
```
**Previous Version Code Snippet for .cpp file**
```
//TestPushNotificationService.cpp

void TestPushNotificationService::registerDeviceToken(Ref *sender)
{
    //Calling PushNotification service API
    PushNotificationService *pushService = App42API::BuildPushNotificationService();
    pushService->registerDeviceToken(deviceToken, userName, deviceType, this, callfuncND_selector(HelloWorld::onPushRequestCompleted));
}

void TestPushNotificationService::onPushRequestCompleted(cocos2d::Node *sender, void *response)
{
    App42PushNotificationResponse *pushResponse = (App42PushNotificationResponse*)response;
    printf("\ncode=%d",pushResponse->getCode());
    printf("\nResponse Body=%s",pushResponse->getBody().c_str());
    if (!pushResponse->isSuccess)
    {
        printf("\nerrordetails:%s",pushResponse->errorDetails.c_str());
        printf("\nerrorMessage:%s",pushResponse->errorMessage.c_str());
        printf("\nappErrorCode:%d",pushResponse->appErrorCode);
        printf("\nhttpErrorCode:%d",pushResponse->httpErrorCode);
    }
    else
    {
        for(std::vector<App42PushNotification>::iterator it = pushResponse->notification.begin(); it != pushResponse->notification.end(); ++it)
        {
            printf("\n UserName=%s",it->userName.c_str());
            printf("\n Message=%s\n",it->message.c_str());
        }
    }
}

```

__New Version Code Snippet .cpp file__
```
//TestPushNotificationService.cpp

void TestPushNotificationService::registerDeviceToken(Ref *sender)
{
	//Calling PushNotification service API
    PushNotificationService *pushService = App42API::BuildPushNotificationService();
    pushService->RegisterDeviceToken(deviceToken, userName, IOS, this, app42callfuncND_selector(TestPushNotificationService::onPushRequestCompleted));
}

//Callback method definition
void TestPushNotificationService::onPushRequestCompleted(App42CallBack *sender, void *response)
{
    App42PushNotificationResponse *pushResponse = (App42PushNotificationResponse*)response;
    printf("\ncode=%d",pushResponse->getCode());
    printf("\nResponse Body=%s",pushResponse->getBody().c_str());
    if (pushResponse->isSuccess)
    {
        for(std::vector<App42PushNotification>::iterator it = pushResponse->notifications.begin(); it != pushResponse->notifications.end(); ++it)
        {
            printf("\n UserName=%s",it->userName.c_str());
            printf("\n Message=%s\n",it->message.c_str());
            
            for(std::vector<App42Channel>::iterator channel = it->channelArray.begin(); channel != it->channelArray.end(); ++channel)
            {
                printf("\n Channel Name=%s",channel->channelName.c_str());
                printf("\n Description=%s\n",channel->description.c_str());
            }
        }
    }
    else
    {
        printf("\nerrordetails:%s",pushResponse->errorDetails.c_str());
        printf("\nerrorMessage:%s",pushResponse->errorMessage.c_str());
        printf("\nappErrorCode:%d",pushResponse->appErrorCode);
        printf("\nhttpErrorCode:%d",pushResponse->httpErrorCode);
    }
}

```
