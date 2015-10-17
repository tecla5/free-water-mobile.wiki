Welcome to the free-water wiki!

## pre installed
nvm

> npm install -g bower

> npm install -g json-server

> npm install -g cordova

### install java



### install android sdk and export vars

```sh 
export ANDROID_SDK="/opt/software/android-sdk"
export ANDROID_NDK="/opt/software/android-ndk"
export ANDROID_HOME="$ANDROID_SDK"
export ANDROID_PLATFORM_TOOLS="$ANDROID_SDK/platform-tools"
export PATH="${PATH}:$ANDROID_HOME/tools:$ANDROID_PLATFORM_TOOLS"
```


## Install

> cd www && bower install

> npm install

> cordova platform add browser

> cordova platform add android

## Run

> json-server --watch db.json

### Browser: 

> cordova run browser  [--target firefox]

### Android: 

> cordova run android
