<img src="http://www.babator.com/wp-content/uploads/2016/03/logo.png" alt="Babator Icon" />

Getting Started
======

**Babator SDK** can be added to any project (big or small) in a matter of minutes (maybe even seconds if you're super speedy).

Overview
-------
This SDK wraps Babator Cloud API. The SDK is provided as an Android Library project that can be included in your application with Gradle.

Prerequisites
-------
In order to use this SDK, you need to obtain an API key from Babator.

Features
-------
* Fully implemented interface to Babator REST api
* VideoView support
* ExoPlayer support
* JWPlayer support
* MediaPlayer (android.media.MediaPlayer)
* Auto play of next recommendation
* Full screen & inline support
* Ads. support
* Device orientation support

Download
-------
Add the library as a dependency in your build.gradle file.
```
dependencies {
    compile 'com.babator.babatorui:babatorui:X.X.X.X’
}
```

where X.X.X.X is the your preferred version. For more details, see the project on [Bintray](https://bintray.com/danshneider/maven/babatorui/view)


Demo App
-------
The demo application 'Babator Android Demo App' demonstrates how to use the Babator SDK for Android.
The demo code provides activities with a VideoView, SimpleExoPlayer, JWPlayer and android MediaPlayer.
Babator recommendations will play automatically once video content ends or displayed on top of the player while pausing current video.

(https://github.com/Babator/android-demo-app)

[Next Step](https://github.com/Babator/Babator-android-native-SDK/wiki/How-To-Use)
