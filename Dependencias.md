# Dependencias

En esta sección agregaremos todas las librerías mencionadas anteriormente:

## RETROFIT LIBS VERSIONS
```toml
[versions]
retrofit = "2.11.0"

[libraries]
retrofit = { module = "com.squareup.retrofit2:retrofit", version.ref = "retrofit" }
retrofit-converter-kotlinx-serialization = { group = "com.squareup.retrofit2", name = "converter-kotlinx-serialization", version.ref = "retrofit" }
```


## RETROFIT BUILD GRADLE APP
```kotlin
implementation(libs.retrofit)
implementation(libs.retrofit.converter.kotlinx.serialization)
```