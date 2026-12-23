# 12. Development & Testing

## Building the Library & Sample APK

```sh
# Build the library release AAR
./gradlew :book-kit:assembleRelease

# Build the sample app debug APK
./gradlew :sample:assembleDebug
```

## Running Unit & Fixture Tests

`BookKitTest` uses `quickjs-kt-jvm` to run QuickJS tests directly on the JVM without an Android device:

```sh
./gradlew :book-kit:testDebugUnitTest --tests "dev.synthetiq.bookkit.BookKitTest"
```

## Running Live Compatibility Tests

`LiveKitCompatTest` exercises live manga modules end-to-end inside `BookKit` when `RUN_LIVE_TESTS=1` is set:

```sh
RUN_LIVE_TESTS=1 ./gradlew :book-kit:testDebugUnitTest --tests "dev.synthetiq.bookkit.LiveKitCompatTest"
```

## Installing the Sample App on Emulator / Device

```sh
adb install -r sample/build/outputs/apk/debug/sample-debug.apk
adb shell am start -n dev.synthetiq.bookkit.sample/.MainActivity
```

→ Next: [API Reference](API-Reference)
