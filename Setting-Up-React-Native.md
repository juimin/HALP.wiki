# How to not be confused by React Native
Courtesy of Alex Gilbert

## Initial Configuration

### Dependencies
- Node JS (just get the most recent one)
- Java 8 JDK/SDK
- Android Studio
  - Android SDK
  - Android 6.0 (Marshmallow) API
  - Android SDK Platform
  - Android Virtual Device (Emulator)

Follow instructions [here](https://facebook.github.io/react-native/docs/getting-started.html) if the short version below doesn't help
 
## Set up Project
Navigate to the client directory in our project repo 

```
$GOPATH/src/github.com/JuiMin/HALP/client/HALPTEST
```

Use the following commands to create a react native application
```
create-react-native-app HalpTest
cd HalpTest
npm i -g react-native-cli
npm run eject
```
 - When prompted for how the app will appear, use "HALP"
 - When prompted for project name use "HalpTest"

Open HalpTest folder in Android Studio and let it index.
"Frameworks detected" will pop up, click Configure and then OK

## Installing Packages
We should be able to use the same package.json for installing packages, and this should be in the repository.

Just run ```npm install```.

## Linking Packages
```react-native link``` should automatically link each package

```react-native-image-picker``` requires some additional permissions config: open ```HalpTest/android/app/src/main/AndroidManifest.xml``` and add these two lines:
```
<uses-permission android:name="android.permission.CAMERA" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"/>
```

## Fixing Broken Things
Open ```HalpTest/android/app/build.gradle```. Inside ```dependencies{}```, replace ```compile "com.facebook.react:react-native:+"``` with ```compile ("com.facebook.react:react-native:0.54.4") { force = true }```

## Start the Development Script
```
npm run android
```
if that fails, 
```cd android && gradlew clean```
and try running again