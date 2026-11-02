# Build and Install

Requires Android Studio or the Android SDK (platform 35) and JDK 17.

```bash
export ANDROID_HOME=~/Android/Sdk
cd android
./gradlew testDebugUnitTest   # DSP tests
./gradlew installDebug        # install on a connected phone
```

Release signing reads `TIMEGRAPHER_KEYSTORE_PROPERTIES` or `~/Android/keystore/keystore.properties`
(`storeFile`, `storePassword`, `keyAlias`, `keyPassword`). Without it the release build is unsigned.

Minimum Android version: 8.0 (API 26).
