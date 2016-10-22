# Android Support Plugin

This plugin provides support 'propertizing' and centralizing the majority of the settings that one has to set on each android project. It gets tedious and it becomes easy for a large project to have drifting 

- minSdkVersion
- compileSdk
- version numbers
- version codes
- exclusions like META-INF stuff
- signing configs

It's irritating to the say the least. The android-support plugin resolves all of this letting you set your project defaults into `gradle.properties` and auto apply them to your android projects.

## Dependencies

It needs some basic settings in `gradle.properties`

````
android.buildToolsVersion=23.0.3
android.compileSdkVersion=23
android.minSdkVersion=15
android.targetSdkVersion=23
android.versionCode=1
# path is relative from the project dir
android.signingConfigs.release.storeFile=../keystore.jks
android.signingConfigs.release.storePassword=password
android.signingConfigs.release.keyAlias=GradleFury
android.signingConfigs.release.keyPassword=password

````

That's it.