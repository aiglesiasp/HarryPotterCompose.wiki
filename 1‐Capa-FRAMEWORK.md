En esta capa tendremos todo la relacionado con las comunicaciones hacia la API, bases de datos, etc...
Es la encargada de generar las clases necesarias para trabajar con librerías de terceros

### `1. Agregar las dependencias de Retrofit, OKHTTP y KotlinXSerialization`
Para iniciar con la configuración de la API en nuestro proyecto, debemos agregar las dependencias de Retrofit, OKHTTP y KotlinXSerialization en el archivo `build.gradle`.

*(VER APARTADO DEPENDENCIAS)*

### `2. Crear Modelo Datos Remoto`
Creamos un modelo de datos remoto que será igual a la respuesta recibida por la API. Utilizamos las anotaciones de KotlinXSerialization para el mapeo de datos.
```kotlin
@Serializable
data class CharacterRemote(
    val id: String,
    val name: String,
    @SerialName("alternate_names") val alternateNames: List<String>?,
    val species: String?,
    val gender: String?,
    val house: String?,
    val dateOfBirth: String?,
    val yearOfBirth: Int?,
    val wizard: Boolean?,
    val ancestry: String?,
    val eyeColour: String?,
    val hairColour: String?,
    val wand: Wand?,
    val patronus: String?,
    val hogwartsStudent: Boolean?,
    val hogwartsStaff: Boolean?,
    val actor: String?,
    @SerialName("alternate_actors") val alternateActors: List<String>?,
    val alive: Boolean?,
    val image: String?
)

@Serializable
data class Wand(
    val wood: String?,
    val core: String?,
    val length: Double?
)
```

### `3. Crear ApiService`
Creamos una interfaz `ApiService` que definirá los endpoints de la API. Aquí es donde especificamos los diferentes tipos de solicitudes HTTP y sus rutas.
```kotlin
interface CharacterApiService {
    @GET("/api/characters")
    suspend fun fetchAllCharacters(): List<CharacterRemote>
}
```

### `4. Crear ApiClient`
Finalmente el útlimo paso es crear una clase `ApiClient` que se encargará de configurar Retrofit. Esta clase incluirá la base URL y los convertidores necesarios.
```kotlin
class ApiClient {

    private val BASE_URL = "https://hp-api.onrender.com"
    
    private val json = Json {
        ignoreUnknownKeys = true
    }

    private val retrofit = Retrofit.Builder()
            .baseUrl(BASE_URL)
            .addConverterFactory(json.asConverterFactory("application/json".toMediaType()))
            .build()
    }

    val characterApiService: CharacterApiService = retrofit.create<CharacterApiService>()
}
```
---
De esta manera, hemos completado la configuración básica para la parte de la API en la capa **FRAMEWORK** de nuestro proyecto en Android Studio con Kotlin y Jetpack Compose. Este procedimiento nos permite interactuar con la API y manejar solicitudes de manera eficiente. En los próximos pasos, integraremos esta configuración con otras capas del proyecto.
