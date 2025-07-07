First you need to make sure you have installed the Flutter SDK, had a Firebase account, and created a Flutter project. 

For creating the Firebase project you need to go to the console, click 'Add project' and follow the setup steps, then you will go to the Firebase project dashboard. 

On the dashboard, you will click Add app then Android enter a package name like 'com.example.myapp', add a nickname (optional), and for debug signing click SHA-1.

You will need to download the google-services.json they will give you and place it in your project at android/app/google-services.json.

Add the dependencies in the pubspec.yaml file like:
dependencies:
  flutter:
    sdk: flutter
  cloud_firestore: ^4.13.0
  firebase_auth: ^4.15.0
  firebase_core: ^2.30.0

the run the command: flutter pub get, in the terminal to fetch packages needed from the Dart pub repository. Installs it in a .dart_tool directory. 

To configure Android for Firebase will need to add to both build.gradle.kts files:
For the android/build.gradle.kts you will add this inside the buildscript near the bottom of the file, if not there, create your own:
dependencies {
        classpath("com.android.tools.build:gradle:8.1.2")
        classpath("com.google.gms:google-services:4.3.15")
    } 

For the android/app/build.gradle.kts, add this to the bottom of the file:
apply(plugin = "com.google.gms.google-services")

Initialize Firebase in Flutter by changing the void main function in main.dart to:
void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await Firebase.initializeApp();
  runApp(MyApp());
}

You may need to add the imports to the main.dart:
import 'package:flutter/material.dart';
import 'package:firebase_core/firebase_core.dart';

fun the app using the terminal command: flutter run

An error I have gotten during the initialization, was:
PlaformException(channel-error, Unable to establish connection on channel., null,null)

I followed the instructions in this video to fix it: https://www.youtube.com/watch?v=IIbxPis0McQ&list=LL&index=1