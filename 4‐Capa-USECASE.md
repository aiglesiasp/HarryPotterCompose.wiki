## **CREACIÓN DE LA CAPA USECASE**

Esta capa es la que se va a utilizar para cada uno de los casos de uso. Su función es básicamente llamar a uno de los métodos concretos de algún repositorio. De esta manera, tenemos bien diferenciado cada uno de los servicios en un caso de uso.

### `1. Crear caso de uso FetchAllCharacterUseCase en la capa UseCase`
Creamos la clase `FetchAllCharacterUseCase` que llamara el CharacterRepositoryImpl

```kotlin
class FetchAllCharacterUseCase {

    private val repository = CharacterRepositoryImpl()

    suspend operator fun invoke(): List<Character> = repository.getCharacters()
}
```
