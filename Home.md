
# Welcome to the BaseUtils wiki! -  [![version](https://img.shields.io/badge/version-1.0.5.RC-yellow.svg)](https://semver.org)


## Why use BaseUtils?
BaseUtils is a toolbox to help you interact with the android system and codeless.

## How to use Base Utils?

 1. Add it to your root build.gradle at the end of repositories

````
allprojects {
	repositories {
		...
		maven { url 'https://jitpack.io' }
	}
}
````

 2. Add the dependency
 ````css
dependencies {
		implementation 'com.github.MrNinso:BaseUtils:1.0.5.RC'
}
````

3.  (Optional) Add this line to your main activity or in your application class if you need to use some android features

````
BaseDevice.getApp(this.getApplication());
````