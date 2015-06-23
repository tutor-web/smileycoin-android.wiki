Before starting, make sure you have the following installed:

* Maven 3.1.1
* Android SDK
* Java 7

(The paths to all of the above need to be included in the PATH variable.)

In your working directory:

```
$ git clone https://github.com/tutor-web/smileycoinj.git
$ git clone https://github.com/tutor-web/smileycoin-android.git
$ cd smileycoinj
$ mvn clean install -DskipTests
$ mvn install:install-file -Dfile=core/target/smileycoinj-1.0.jar -DgroupId=com.google -DartifactId=smileycoinj -Dversion={version} -Dpackaging=jar -DgeneratePom
$ mvn clean install -DskipTests
$ cd ../smileycoin-android
$ mvn clean install -DskipTests
```

To run on your android device you need:

* To have the device connected via USB
* Developer mode enabled on the device
* USB debugging enabled on the device

Run the following:

```
$ cd smileycoin-android/wallet
$ mvn clean install android:deploy android:run -DskipTests
```


