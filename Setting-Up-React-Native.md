# How to not be confused by React Native
Courtesy of Alex Gilbert

## Initial Configuration

### Dependancies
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

If you have to re-add packages (I can't see how this would ever occur), use these packages initially
```
npm i @terrylinla/react-native-sketch-canvas --save
react-native link @terrylinla/react-native-sketch-canvas
npm i react-native-vector-icons --save
```

## Removing the fixtures packages json
Icons are broken unless we do this apparently
You can do this manually
```
rm ./node_modules/react-native/local-cli/core/__fixtures__/files/package.json -f
```
or add it to package.json
```
"postinstall": "rm ./node_modules/react-native/local-cli/core/__fixtures__/files/package.json -f"
```

## Linking Icons
```
react-native link react-native-vector-icons
```
**IF THAT DOESNT WORK** then edit ```android/app/build.gradle```
add this line to the end of file: 
```
apply from: "../../node_modules/react-native-vector-icons/fonts.gradle"
```

## Redux and React Navigation
```
npm install --save react-navigation
npm install --save react-redux
```
## Start the Development Script
```
npm run android
```
if that fails, 
```cd android && gradlew clean```
and try running again