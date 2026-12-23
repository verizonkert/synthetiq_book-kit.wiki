# 03. Installation & Setup

## Requirements

- **minSdk**: `24` (Android 7.0)
- **compileSdk**: `35`
- **Java**: `17`
- **Kotlin**: `2.0.21+`

## Step 1: Add JitPack Repository

In your root `settings.gradle.kts`:

```kotlin
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        maven { url = uri("https://jitpack.io") }
    }
}
```

## Step 2: Add the Dependency

In your app module's `build.gradle.kts`:

```kotlin
dependencies {
    implementation("com.github.verizonkert:synthetiq_book-kit:v0.1.0")
}
```

*(If you are developing inside the multi-module repo locally, use `implementation(project(":book-kit"))`.)*

## Step 3: Android Permissions

`book-kit` declares `android.permission.INTERNET` in its library manifest, which merges automatically into your app's `AndroidManifest.xml`.

## Step 4: ProGuard / R8 Rules

`book-kit` ships `consumer-rules.pro` automatically with its AAR so `kotlinx.serialization` models and `quickjs-kt` bindings are preserved in release builds:

```proguard
-keepattributes *Annotation*
-keepclassmembers class dev.synthetiq.bookkit.model.** { *; }
-keep class dev.synthetiq.bookkit.model.**$$serializer { *; }
-keep class com.dokar.quickjs.** { *; }
```

→ Next: [04. Repository & Catalog System](04-Repository-and-Catalog-System)
