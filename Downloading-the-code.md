``
git clone https://github.com/eucm/ead
``

## General Requirements
* [Maven 3.0.5](http://maven.apache.org/docs/3.0.5/release-notes.html)
* Set ANDROID_HOME enviroment pointing to Android SDK
* Install Andrioid SDK Platform Level 15

### Specific Ubuntu 13.04 64 bits installation instructions for Android support
* Install [Maven 3.0.5](http://maven.apache.org/docs/3.0.5/release-notes.html)
* Install JDK >= 6: ``sudo apt-get install openjdk-6-jdk``
* Install Android SDK:
```
cd /opt/
sudo wget https://dl.google.com/android/android-sdk_r22.3-linux.tgz
sudo tar -xzvf android-sdk_r22.3-linux.tgz
sudo mv android-sdk-linux android-sdk
echo "ANDROID_HOME=/opt/android-sdk" | sudo tee -a /etc/environment
```
* Android SDK binaries are compiled to 32 bit libraries, so it is needed to install the 32 bit compatibility libraries:
    * [Option 1](http://stackoverflow.com/questions/2710499/android-sdk-on-a-64-bit-linux-machine): ``sudo apt-get install ia32-libs``
    * [Option 2 (less dependencies)](http://stackoverflow.com/a/10473415): ``sudo apt-get install libstdc++6:i386 libgcc1:i386 zlib1g:i386 libncurses5:i386`` and if you want to use the emulator ``sudo apt-get install libsdl1.2debian:i386``
* Install Platform tools, build tools, and APIs:
    * Option 1: Using the ADT Manager inside Eclipse
    * Option 2: [Install using the terminal](http://stackoverflow.com/questions/4681697/is-there-a-way-to-automate-the-android-sdk-installation)
```
cd /opt/android-sdk
# List available packages to install or update
./tools/android-sdk list sdk -u
   1- Android SDK Platform-tools, revision 19
   2- Android SDK Build-tools, revision 19
   3- Documentation for Android SDK, API 19, revision 1
   4- SDK Platform Android 4.4, API 19, revision 1
   5- SDK Platform Android 4.3, API 18, revision 2
   6- SDK Platform Android 4.2.2, API 17, revision 2
   7- SDK Platform Android 4.1.2, API 16, revision 4
   8- SDK Platform Android 4.0.3, API 15, revision 3
   9- SDK Platform Android 4.0, API 14, revision 3
  10- SDK Platform Android 3.2, API 13, revision 1
  11- SDK Platform Android 3.1, API 12, revision 3
  12- SDK Platform Android 3.0, API 11, revision 2
  13- SDK Platform Android 2.3.3, API 10, revision 2
  14- SDK Platform Android 2.2, API 8, revision 3
  15- SDK Platform Android 2.1, API 7, revision 3
  16- SDK Platform Android 1.6, API 4, revision 3
  17- SDK Platform Android 1.5, API 3, revision 4
  ...
# Now install minimum compontents: platform-tools, build-tools and required APIs
./tools/android update sdk -u --filter 1,2,4,8
```