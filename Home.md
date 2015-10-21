Welcome to the free-water wiki!

## pre installed
nvm

```sh
npm install -g bower
npm install -g json-server
npm install -g cordova
```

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

test:
> android

> adv

## Install

```sh
cd www && bower install && cd ..
npm install
cordova platform add browser
cordova platform add android
```

## Run App

### Run Server:
> json-server --watch db.json

### Run Client: 

A) Browser:
> cordova run browser  [--target firefox]

B) Android: connect a mobile with version ^4.4.3
> cordova run android

C) Emulate:
> cordova emulate android



