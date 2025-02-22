## Pasos a seguir para inyectar DaggerHilt

### `1. CLASE APP`
Es la clase principal y se crea para dar un punto de entrada a Hilt.  
Para ello, creamos una clase vacía llamada `App` con la anotación `@HiltAndroidApp`, de esta manera:
```kotlin
@HiltAndroidApp
class App: Application()
```

Y agregamos al **Manifest** el punto de entrada:
```kotlin
<application
        android:name=".App"
```

### 2. `MAIN ACTIVITY`
Agregamos la anotación de **Hilt** para la actividad principal como punto de entrada.
```kotlin
@AndroidEntryPoint
class MainActivity : ComponentActivity() {...}
```

### 3. `VIEWMODELS`
Agregar la anotación de **Hilt** a los `ViewModels` y el `@Inject` para las dependencias.
```kotlin
@HiltViewModel
class CharacterViewModel @Inject constructor(
    private val useCase: FetchAllCharacterUseCase
): ViewModel() {...}
```

### 4. `INJECT`
El `@Inject constructor` lo agregaremos tanto en el `UseCase`, `Repositorio` y `DataSource` para decirle que estamos inyectando por constructor a través de Hilt.
```kotlin
class CharacterRepositoryImpl @Inject constructor(
    private val characterRemoteDataSource: CharacterRemoteDataSource
): CharacterRepository {...}
```

## `CAPA DI`
Vamos a crear una nueva carpeta llamada DI donde crearemos los modulos necesarios para proveer todas esas dependencias

### `5. CREAMOS NETWORKMODULE`
En esta parte se gestionará todo lo relacionado con Retrofit para poder inyectarlo de alguna manera, ya que no tenemos control sobre ello.  
Para eso creamos un `NetworkModule` que se va a encargar de proveernos de esos métodos de la parte de Retrofit.  
Podemos definir dentro las partes que necesitamos de Retrofit, de esta manera podemos eliminar el `ApiClient`.
```kotlin
@Module
@InstallIn(SingletonComponent::class)
class NetworkModule {

    private val BASE_URL = "https://hp-api.onrender.com"

    @Provides
    fun providesJson(): Json = Json {
        ignoreUnknownKeys = true
    }

    @Provides
    fun providesRetrofit(json: Json): Retrofit {
        return Retrofit.Builder()
            .baseUrl(BASE_URL)
            .addConverterFactory(json.asConverterFactory("application/json".toMediaType()))
            .build()
    }

    @Provides
    fun providesCharacterService(retrofit: Retrofit): CharacterApiService {
        return retrofit.create<CharacterApiService>()
    }
}
```

### `6. CREAMOS REMOTEMODULE`
Mismo caso para poder inyectar la parte de `DataSource` donde pasada una implementación nos devuelve la Interface
```kotlin
@Module
@InstallIn(SingletonComponent::class)
abstract class RemoteModule {

    @Binds
    abstract fun bindCharacterRemoteDataSource(impl: CharacterRemoteDataSourceImpl): CharacterRemoteDataSource

}
```

### `7. CREAMOS REPOSITORYMODULE`
Lo mismo para la parte de repositorios.
```kotlin
@Module
@InstallIn(SingletonComponent::class)
abstract class RepositoryModule {

    @Binds
    abstract fun bindCharacterRepository(impl: CharacterRepositoryImpl): CharacterRepository

}
```

### `8. SCREENS`
Por último, en las **Screens**, los `ViewModels` los anotamos de la siguiente manera:
```kotlin
@Composable
fun CharacterScreen(
    characterViewModel: CharacterViewModel = hiltViewModel()
){...}
```

Y de esta manera, el `Activity` ya nos queda totalmente limpio.
```kotlin
@AndroidEntryPoint
class MainActivity : ComponentActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            CharacterScreen()
        }
    }
}
```