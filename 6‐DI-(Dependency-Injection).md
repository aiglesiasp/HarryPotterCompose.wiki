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

### `4. Solución Inyección de Dependencias`
Para solucionar esto utilizaremos inyección de dependencias para que automáticamente sepa qué clase debe inyectar y no tener que generarlas nosotros manualmente.
