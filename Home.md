Welcome to the free-water wiki!

## pre installed
nvm  
node v4.1.1


```sh
npm install -g bower
npm install -g json-server
npm install -g cordova
```

`cordova --version`
5.3.3


### install java
[command lines](http://www.webupd8.org/2012/09/install-oracle-java-8-in-ubuntu-via-ppa.html)
```sh
sudo add-apt-repository ppa:webupd8team/java
sudo apt-get update
sudo apt-get install oracle-java8-installer
```
test:
> java -version
>      java version "1.8.0_60"


### install android

[download](http://developer.android.com/sdk/installing/index.html?pkg=tools)
```sh
sudo mv android-sdk_r24.4-linux.tgz /opt/
cd /opt  && sudo tar -xvzf android-sdk_r24.4-linux.tgz && sudo rm android-sdk_r24.4-linux.tgz
sudo chown -R <user>:<user> android-sdk-linux
# sudo chmod -R +r android-sdk-linux

cd
echo 'export ANDROID_HOME=/opt/android-sdk-linux' >> .bashrc
echo 'export PATH=${PATH}:$ANDROID_HOME/tools:$ANDROID_HOME/platform-tools' >> .bashrc

sudo dpkg --add-architecture i386
sudo apt-get update
sudo apt-get install libncurses5:i386 libstdc++6:i386 zlib1g:i386

```

#### adding modules SDK manager
> android

You will require:

1. "SDK Platform" for android-22
2. "Android SDK Platform-tools (latest)
3. "Android SDK Build-tools" (latest)

#### emulator images (avds)


> android avd

You will require:

1. Check to have Desired System Image (haved checked in android-22) running > android sdk. 
* HINT: For a faster emulator, use an Intel System Image and install the HAXM device driver
2. Create an AVD.






## Install

```sh
cd client && bower install && npm install && cd ..
mkdir www
cordova platform add browser
cordova platform add android

cordova plugin add cordova-plugin-geolocation
```

# added by default cordova-plugin-whitelist


## Run App

A) Browser (Develop mode):
> `cd client; gulp serve ; cd ..`

B) Browser (Dist mode):
> `cd client; gulp serve:dist ; cd ..`

C) Browser(with cordova):
> `cordova run browser`  [--target firefox]

[To run with firefox](https://developer.mozilla.org/en-US/docs/Web/Web_Components#Enabling_Web_Components_in_Firefox)

D) Android: connect a mobile with version ^4.4.3
> `cordova run android`

E) Emulate:
> `cordova emulate android` [&& adb logcat]


#### Debugging:

##### Android Debug Bridge
> `adb`

##### enable mobile as developer

> `adb devices`

List of devices attached

1. On mobile go to serial number and click multiple times, this show option developer on settings, then enable developer option. depuracion usb enable.

> `adb devices`

List of devices attached
1111111111111111	unauthorized

2. On mobile go, enable conection USB camara(PTP) 

> `adb devices`

List of devices attached
1111111111111111	device


#### more
[adb commands](http://developer.android.com/intl/es/tools/help/adb.html#commandsummary)

##### set geo on emulator
`telnet localhost 5554`

`geo fix 101.689453 3.074695`

---------
## Notes:

Minimum Android and SDK versions
To gain native browser support for all of the web component APIs (HTML Imports, Custom elements, <template>, Shadow DOM), you need Chrome 36+. That’s why it’s important to target Android 5.0.1+ (SDK version 21), where Chrome 37.0.0.0 is the default WebView. Targeting pre-Android L means you’ll be need Polymer’s polyfills and won’t see the awesome performance benefits of native browser support.

Note Polymer does work under Android 4.4.3+, but it will use the polyfills. KitKat ships with a Chromium-based WebView, but it is version 33.0.0.0.