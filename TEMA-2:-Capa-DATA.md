### Aquí empezamos con la creación de la capa Data. Para comunicarla con Framework utilizaremos interfaces o protocolos.

## `1. Interface CharacterRemoteDataSource`
Creamos la interface en la capa Data y la utilizaremos en la capa Framework para que se puedan comunicar
```kotlin
interface CharacterRemoteDataSource {
    suspend fun getCharacters(): List<CharacterRemote>
}
```

## `2. Implementación CharacterRemoteDataSourceImpl`
La implementación la creamos en la capa Framework.
```kotlin
class CharacterRemoteDataSourceImpl : CharacterRemoteDataSource {

    private lateinit var api: ApiClient

    override suspend fun getCharacters(): List<CharacterRemote> = api.characterApiService.fetchAllCharacters()
}
```