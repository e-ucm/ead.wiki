This page documents the artifacts the are generated during a release process and the release process itself. Currently this page describes the process done in eAdventure 1.x and the release process that is currently done in eAd 2 in order to automatize the process.

# Release artifacts

There 2 main types of artifacts generated during the release process:
* The **editor** (A.K.A. eAd platform)
* Specific **games**

For both of these types of artifacts, depending of the target platform the observable artifacts are different.

## Editor

This artifact includes the authoring platform and the embedded engine that will be used to generate the games.

### Desktop

Desktop distribution includes both the binary version of our platform and *embedded JRE* in order to minimize the dependencies and avoid any inconsistencies between the JRE used during development and the JRE used to run the editor. Note that this embedded JRE is a full JRE and is not related to [Java Embedded JRE](http://www.oracle.com/technetwork/java/embedded/overview/getstarted/index.html).

Once installed the structure of the exploded artifact is as follows:
* jre/ : This folder contains the binary distribution of the OpenJDK for the specific target platform ( Windows 32/64, Linux 32/64, Mac).
* libs/ : This folder contains the jar files that comprises the eAd platform.
* *launcher* : Platform specific launchers.

#### Multiplatform

The multiplatform artifact is a .zip / tar.gz  that includes the folders plus generic terminal launchers:
* *eadventure-editor.bat* :
* *eadventure-editor.sh* :
* *eadventure-editor.app* : 

#### Windows

#### Mac OSX

#### Linux

### Android

### HTML5

## Games

### Desktop

### Android

### HTML5

# Release process

## Desktop

## Android

## HTML5