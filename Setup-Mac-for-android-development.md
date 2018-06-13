### I used this link:
https://ionicframework.com/docs/intro/deploying/

### Steps
- Install java sdk 1.8 or high apparently (I just used 1.8 though)
- Install Android Home Studio
	-- Start Android Home Studio and setup everything, and make sure I download the latest SDK and make sure that the licence has been accepted
- Install Gradle - I used home-brew: brew install gradle


### Put this in your bash_profile
```
export ANDROID_HOME=/Users/caswork/Library/Android/sdk
export export PATH=${PATH}:$ANDROID_HOME/tools:$ANDROID_HOME/platform-tools
export JAVA_HOME=`/usr/libexec/java_home -v 1.8`
```