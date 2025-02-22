## **INYECCIÓN DE DEPENDENCIAS**

Ahora que tenemos un flujo completo desde la capa de UI hasta Framework, pasando por UseCase, Domain y Data, vamos a realizar la inyección de dependencias para que sea más fácil utilizar clases en otras clases. Para ello utilizaremos **Dagger Hilt**.

### `1. Inyectar Dependencias en build.gradle`
*(VER APARTADO DEPENDENCIAS)*

### `2. Aplicamos Inversión de Dependencias`
Cada uno de los parámetros que utilizamos en las clases se los vamos a pasar por parámetro en vez de instanciarlas en la propia clase.  
Por ejemplo, en vez de crear el repositorio dentro de `UseCase`, se lo pasamos como parámetro utilizando la Interface o Protocolo creado de esta manera:
```kotlin
class FetchAllCharacterUseCase (
    private val repository: CharacterRepository
) {
    suspend operator fun invoke(): List<Character> = repository.getCharacters()
}
```

### `3. Complicaciones`
Al pasarlo por parámetros se nos genera un problema en la parte de la screen, ya que perdemos totalmente esa separación por capas al tener que instanciar todos los componentes.
```kotlin
class MainActivity : ComponentActivity() {

    private val apiClient = ApiClient()
    private val remoteDataSource = CharacterRemoteDataSourceImpl(apiClient = apiClient)
    private val repository = CharacterRepositoryImpl(characterRemoteDataSource = remoteDataSource)
    private val useCase = FetchAllCharacterUseCase(repository = repository)
    private val characterViewModel = CharacterViewModel(useCase = useCase)

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            CharacterScreen(
                 characterViewModel = characterViewModel
            )
        }
    }
}
```

### 4. Solución Inyección de Dependencias
Para solucionar esto utilizaremos inyección de dependencias para que automáticamente sepa qué clase debe inyectar y no tener que generarlas nosotros manualmente.

### 5. CLASE `APP`
Es la clase principal y se crea para dar un punto de entrada a Hilt.  
Para ello, creamos una clase vacía llamada `App` con la anotación `@HiltAndroidApp`, de esta manera:

Y agregamos al **Manifest** el punto de entrada:

### 6. `MAIN ACTIVITY`
Agregamos la anotación de **Hilt** para la actividad principal como punto de entrada.

### 7. `VIEWMODELS`
Agregar la anotación de **Hilt** a los `ViewModels` y el `@Inject` para las dependencias.

### 8. `INJECT`
El `@Inject constructor` lo agregaremos tanto en el `UseCase`, `Repositorio` y `DataSource` para decirle que estamos inyectando por constructor a través de Hilt.

### 9. CREAMOS `NETWORKMODULE`
En esta parte se gestionará todo lo relacionado con Retrofit para poder inyectarlo de alguna manera, ya que no tenemos control sobre ello.  
Para eso creamos un `NetworkModule` que se va a encargar de proveernos de esos métodos de la parte de Retrofit.  
Una vez creado, podemos definir dentro las partes que necesitamos de Retrofit, de esta manera podemos eliminar el `ApiClient`.

### 10. CREAMOS `REMOTEMODULE`
Mismo caso para poder inyectar la parte de `DataSource` donde por cada interfaz nos devolverá la implementación.

### 11. CREAMOS `REPOSITORYMODULE`
Lo mismo para la parte de repositorios.

### 12. En las Screens
Por último, en las **Screens**, los `ViewModels` los anotamos de la siguiente manera:

Y de esta manera, el `Activity` ya nos queda totalmente limpio.
