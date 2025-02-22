# Dependencias

En esta sección agregaremos todas las librerías mencionadas anteriormente:

## `1-RETROFIT`
```toml
#### LIBS VERSIONS
[versions]
retrofit = "2.11.0"

[libraries]
retrofit = { module = "com.squareup.retrofit2:retrofit", version.ref = "retrofit" }
retrofit-converter-kotlinx-serialization = { group = "com.squareup.retrofit2", name = "converter-kotlinx-serialization", version.ref = "retrofit" }
```

```kotlin
#### BUILD GRADLE APP
implementation(libs.retrofit)
implementation(libs.retrofit.converter.kotlinx.serialization)
```

***

## `2-KotlinXSerialization`
#### LIBS VERSIONS
```toml
[versions]
kotlinxSerializationJson = "1.8.0"

[libraries]
kotlinx-serialization-json = { module = "org.jetbrains.kotlinx:kotlinx-serialization-json", version.ref = "kotlinxSerializationJson" }

[plugins]
kotlinxSerialization = { id = "org.jetbrains.kotlin.plugin.serialization", version.ref = "kotlin" }
```

#### BUILD GRADLE APP
```kotlin
implementation(libs.kotlinx.serialization.json)

alias(libs.plugins.kotlinxSerialization)
```

#### BUILD GRADLE PROJECT
```kotlin
alias(libs.plugins.kotlinxSerialization) apply false
```

***

## `3-OKHTTP`
#### LIBS VERSIONS
```toml
[versions]
okhttp = "4.12.0"

[libraries]
okhttp = { module = "com.squareup.okhttp3:okhttp", version.ref = "okhttp" }
```

#### BUILD GRADLE APP
```kotlin
implementation(libs.okhttp)
```

***

## `4-COIL`
#### LIBS VERSIONS
```toml
[versions]
coilCompose = "2.6.0"

[libraries]
coil-compose = { module = "io.coil-kt:coil-compose", version.ref = "coilCompose" }
```

#### BUILD GRADLE APP
```kotlin
implementation(libs.coil.compose)
```

***

## `5-NAVIGATION`
#### LIBS VERSIONS
```toml
[versions]
navigationCompose = "2.8.7"

[libraries]
androidx-navigation-compose = { module = "androidx.navigation:navigation-compose", version.ref = "navigationCompose" }
```

#### BUILD GRADLE APP
```kotlin
implementation(libs.androidx.navigation.compose)
```

***

## `6-ROOM`
#### LIBS VERSIONS
```toml
[versions]
roomKtx = "2.6.1"
ksp = "2.0.0-1.0.22"

[libraries]
androidx-room-ktx = { group = "androidx.room", name = "room-ktx", version.ref = "roomKtx" }
androidx-room-compiler = { group = "androidx.room", name = "room-compiler", version.ref = "roomKtx" }

[plugins]
ksp = { id = "com.google.devtools.ksp", version.ref = "ksp" }
```

#### BUILD GRADLE APP
```kotlin
implementation(libs.androidx.room.ktx)
ksp(libs.androidx.room.compiler)

alias(libs.plugins.ksp)
```

#### BUILD GRADLE PROJECT
```kotlin
alias(libs.plugins.ksp) apply false
```

***

## `7-HILT`
#### LIBS VERSIONS
```toml
[versions]
hilt = "2.51.1"
hiltAndroid = "2.51.1"
hiltCompiler = "2.51.1"
hiltNavigationCompose = "1.2.0"

[libraries]
androidx-hilt-navigation-compose = { module = "androidx.hilt:hilt-navigation-compose", version.ref = "hiltNavigationCompose" }
hilt-android = { module = "com.google.dagger:hilt-android", version.ref = "hiltAndroid" }
hilt-compiler = { module = "com.google.dagger:hilt-compiler", version.ref = "hiltCompiler" }

[plugins]
hilt = { id = "com.google.dagger.hilt.android", version.ref = "hilt"}
```

#### BUILD GRADLE APP
```kotlin
implementation(libs.hilt.android)
ksp(libs.hilt.compiler)
implementation(libs.androidx.hilt.navigation.compose)

alias(libs.plugins.hilt)
```

#### BUILD GRADLE PROJECT
```kotlin
alias(libs.plugins.hilt) apply false
```