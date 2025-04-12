# Dependencias

En esta sección agregaremos todas las librerías mencionadas anteriormente:

## `1-RETROFIT`
```toml
## LIBS VERSIONS
[versions]
retrofit = "2.11.0"

[libraries]
retrofit = { module = "com.squareup.retrofit2:retrofit", version.ref = "retrofit" }
retrofit-converter-kotlinx-serialization = { group = "com.squareup.retrofit2", name = "converter-kotlinx-serialization", version.ref = "retrofit" }
```

```kotlin
// BUILD GRADLE APP
implementation(libs.retrofit)
implementation(libs.retrofit.converter.kotlinx.serialization)
```

***

## `2-KotlinXSerialization`
```toml
## LIBS VERSIONS
[versions]
kotlinxSerializationJson = "1.8.0"

[libraries]
kotlinx-serialization-json = { module = "org.jetbrains.kotlinx:kotlinx-serialization-json", version.ref = "kotlinxSerializationJson" }

[plugins]
kotlinxSerialization = { id = "org.jetbrains.kotlin.plugin.serialization", version.ref = "kotlin" }
```

```kotlin
// BUILD GRADLE APP
implementation(libs.kotlinx.serialization.json)

alias(libs.plugins.kotlinxSerialization)
```


```kotlin
// BUILD GRADLE PROJECT
alias(libs.plugins.kotlinxSerialization) apply false
```

***

## `3-OKHTTP`
```toml
## LIBS VERSIONS
[versions]
okhttp = "4.12.0"

[libraries]
okhttp = { module = "com.squareup.okhttp3:okhttp", version.ref = "okhttp" }
```

```kotlin
// BUILD GRADLE APP
implementation(libs.okhttp)
```

***

## `4-COIL`
```toml
## LIBS VERSIONS
[versions]
coilCompose = "2.6.0"

[libraries]
coil-compose = { module = "io.coil-kt:coil-compose", version.ref = "coilCompose" }
```

```kotlin
// BUILD GRADLE APP
implementation(libs.coil.compose)
```

***

## `5-NAVIGATION`
```toml
## LIBS VERSIONS
[versions]
navigationCompose = "2.8.7"

[libraries]
androidx-navigation-compose = { module = "androidx.navigation:navigation-compose", version.ref = "navigationCompose" }
```

```kotlin
// BUILD GRADLE APP
implementation(libs.androidx.navigation.compose)
```

***

## `6-ROOM`
```toml
## LIBS VERSIONS
[versions]
roomKtx = "2.6.1"
ksp = "2.0.0-1.0.22"

[libraries]
androidx-room-ktx = { group = "androidx.room", name = "room-ktx", version.ref = "roomKtx" }
androidx-room-compiler = { group = "androidx.room", name = "room-compiler", version.ref = "roomKtx" }

[plugins]
ksp = { id = "com.google.devtools.ksp", version.ref = "ksp" }
```

```kotlin
// BUILD GRADLE APP
implementation(libs.androidx.room.ktx)
ksp(libs.androidx.room.compiler)

alias(libs.plugins.ksp)
```

```kotlin
// BUILD GRADLE PROJECT
alias(libs.plugins.ksp) apply false
```

***

## `7-HILT`
```toml
## LIBS VERSIONS
[versions]
hilt = "2.51.1"
hiltNavigationCompose = "1.2.0"
ksp = "2.0.0-1.0.22"

[libraries]
androidx-hilt-navigation-compose = { module = "androidx.hilt:hilt-navigation-compose", version.ref = "hiltNavigationCompose" }
hilt-android = { module = "com.google.dagger:hilt-android", version.ref = "hilt" }
hilt-compiler = { module = "com.google.dagger:hilt-compiler", version.ref = "hilt" }

[plugins]
hilt = { id = "com.google.dagger.hilt.android", version.ref = "hilt"}
ksp = { id = "com.google.devtools.ksp", version.ref = "ksp" }
```

```kotlin
// BUILD GRADLE APP
implementation(libs.hilt.android)
ksp(libs.hilt.compiler)
implementation(libs.androidx.hilt.navigation.compose)

alias(libs.plugins.hilt)
alias(libs.plugins.ksp)
```

```kotlin
// BUILD GRADLE PROJECT
alias(libs.plugins.hilt) apply false
alias(libs.plugins.ksp) apply false
```