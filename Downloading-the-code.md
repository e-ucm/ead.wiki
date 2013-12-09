The first thing you need to know is that we are developing eAdventure on different branches now. The most stable code is always under the **master** branch, while the other branches hold code we are currently working on. We organize these branches according to milestones defined in our roadmap.

At the moment, you can find two different branches on our GitHub repo:
* **master** As said, the most stable code is always here. Currently, it contains...**(Convendría describir, aquí o en otro sitio, qué es lo que puede encontrar el usuario ahora mismo. Qué debería funcionar y que nó debería funcionar. También indicar una forma de comprobar que el proyecto funciona - por ejemplo "tienes que lanzar una clase concreta y te aparecerá una ventana de este estilo")**.
* **origin-widgets** This is the most active branch right now. We are building here the basic structure to get a basic editor running that is able to create an empty data model.

The Git command to clone the repo is:

``
git clone https://github.com/eucm/ead
``

But before you do that, you may want to check that you have all the necessary to run & develop eAdventure. 
## General Requirements
Please check you comply with the following requirements before you go on:
* [Maven 3.0.5](http://maven.apache.org/docs/3.0.5/release-notes.html)
* Set ANDROID_HOME enviroment pointing to Android SDK
* Install Andrioid SDK Platform Level 15

### Specific Ubuntu 13.04 64 bits installation instructions for Android support
Right now, most of our developers are working on Ubuntu, using different IDEs (some use Eclipse, others use Netbeans and we even have IntelliJ fans :). So, if you work on Ubuntu, it should be easy for you to get all settled with your favourite IDE by following the next instructions:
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

### Windows installation instructions
We have also developers working on Windows. It should be easy for you to get eadventure running on this OS as well. 

* First, make sure you have a Java Development Toolkit (JDK) installed and properly set up. You recommend using Oracle's, but only version 6. [Click here for Oracle's JDK 6 (u45)](http://www.oracle.com/technetwork/java/javase/downloads/java-archive-downloads-javase6-419409.html#jdk-6u45-oth-JPR) . You can also try using OpenJDK 6 for Windows, although we haven't tested it yet [Click here to get the unofficial OpenJDK 6 installers for Windows](https://github.com/alexkasko/openjdk-unofficial-builds#openjdk-unofficial-installers-for-windows-linux-and-mac-os-x) .
* After installing JDK, make sure you add JDK_PATH\bin to your PATH environmental variable, and that you create an environmental variable called JAVA_HOME that points to the path where you installed JDK.
* Next, install Apache Maven 3.0.5. You can get it [from here](http://maven.apache.org/download.cgi). Follow the instructions provided there.
* NOTE: Make sure you have properly set up the "M2_HOME" variable before you go on.
* Get a Git client to download the code. For example, you could use SourceTree, which you can download for free [clicking here](http://www.sourcetreeapp.com/).
* Use your client to clone the repo and select the branch you want to checkout (see above for description on branches). You will need to input the next URL: https://github.com/e-ucm/ead.git.
* The last thing you need to do is to import the Maven project to your IDE. For example, you can see how to do it for Eclipse here:

## Setting up the eAdventure Maven project in Eclipse
* First, you need to be sure that you have installed the Maven plugin on your Eclipse. Follow instructions provided [here](http://www.eclipse.org/m2e/download/).
* To import the Maven project, on Eclipse click **File**>**Import**>**Maven**>**Import existing Maven project** and select the main folder where you cloned the eAdventure repo. Eclipse may also ask you to install new Maven-related plugins, but the process is pretty straightforward. 
* A good while after (take into account that Maven needs to resolve and download all dependencies), you will get 10 different projects in your Eclipse. **(AÑADIR DESCRIPCIÓN DE CADA PROYECTO)**

### Eclipse and Android Projects

In order to simplify the integration between m2eclipse (Maven integration for Eclipse) and Android, it is recommended to install the plugins [Eclipse m2e plugins](http://rgladwell.github.io/m2e-android/).

#Troubleshooting
Don't be scared if along the way Eclipse prompts an error on the maven-java-formatter-plugin:0.3.1. That may mean you just need to update your Google plugins on eclipse. **(NOTA PARA MI: PROBAR SOBRE MÁQUINA VIRTUAL. DA LA SENSACIÓN DE QUE LA VERSIÖN DE LOS PLUGINS DE GOOGLE INFLUYE Y MUCHO, PERO AHORA MISMO ES IMPOSIBLE SABERLO CON CERTEZA)**
