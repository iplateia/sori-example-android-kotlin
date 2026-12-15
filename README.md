# SORI Example

This Kotlin example uses [SORI Android SDK 5.4.1](app/build.gradle) for audio recognition.
It is intended for local evaluation and educational use only.

## How to build

Request your application id and secret key from [SORI Console Site](https://console.soriapi.com/account/application/).
Copy `local.properties.dist` to `local.properties` in the project root if the file
does not already exist. Set both values in `local.properties`.

```properties
SORI_APP_ID="YOUR_APP_ID_HERE"
SORI_SECRET_KEY="YOUR_SECRET_KEY_HERE"
```

Run `./gradlew assembleDebug` from the project root to build
`app/build/outputs/apk/debug/app-debug.apk`.

Gradle makes the credentials available as string resources at build time.
The example reads them when initializing the recognizer.

```kotlin
sori = SORIAudioRecognizer(
    getString(R.string.SORI_APP_ID),
    getString(R.string.SORI_SECRET_KEY),
)
```

The ignored `local.properties` file prevents accidental source-control
disclosure, but build-time injection does not make a client credential
unextractable from an APK. Use this resource-based flow only for local,
non-distributed evaluation with application-specific credentials; this
educational sample is not production-ready. Apply protection and rotation
appropriate to your platform and deployment. No client-side packaging or
obfuscation measure can guarantee perfect secrecy. Revoke and reissue any
exposed credential.
