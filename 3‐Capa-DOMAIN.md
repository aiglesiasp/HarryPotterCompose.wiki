## **CREACIÓN DE LA CAPA DOMAIN**

Aquí empezamos con la creación de la capa Domain. Para comunicarla con Data utilizaremos interfaces o protocolos.

### `1. Crear modelo de datos en DOMAIN`
Creamos el modelo de datos base que nos servirá en la aplicación en la parte de UI.
```kotlin
data class Character(
    val id: String,
    val name: String,
    val alternateNames: List<String>,
    val species: String,
    val gender: String,
    val house: String,
    val dateOfBirth: String,
    val yearOfBirth: Int,
    val wizard: Boolean,
    val eyeColour: String,
    val hairColour: String,
    val wand: Wand,
    val patronus: String,
    val hogwartsStudent: Boolean,
    val hogwartsStaff: Boolean,
    val actor: String,
    val alternateActors: List<String>,
    val alive: Boolean,
    val image: String
)

data class Wand(
    val wood: String,
    val core: String,
    val length: Double = 0.0
)
```

### `2. Crear interface CharacterRepository en la capa DOMAIN`
Creamos la interface `CharacterRepository` en la capa Domain, ya que desde aquí tiene acceso al modelo de datos que vamos a devolver y que hemos creado en el paso previo.
```kotlin
interface CharacterRepository {
    suspend fun getCharacters(): List<Character>
}
```

### `3. Crear implementación CharacterRepositoryImpl en la capa DATA`
Su implementación la creamos en la capa DATA, de esta manera podemos transformar los modelos de Remote y Local que nos lleguen a los modelos de DOMAIN.
```kotlin
class CharacterRepositoryImpl : CharacterRepository {

    private val characterRemoteDataSource = CharacterRemoteDataSource()

    override suspend fun getCharacters(): List<Character> = characterRemoteDataSource.getCharacters().map { it.toDomainModel() }
}
```

### `4. Creamos métodos para el mapeo de datos`
Con estos métodos podemos transformar los modelos de remoto a domain, o en un futuro los modelos de local
```kotlin
private fun CharacterRemote.toDomainModel(): Character {
    return Character(
        id = id,
        name = name,
        alternateNames = alternateNames ?: emptyList(),
        species = species ?: "",
        gender = gender ?: "",
        house = house ?: "",
        dateOfBirth = dateOfBirth ?: "",
        yearOfBirth = yearOfBirth ?: 0,
        wizard = wizard ?: false,
        ancestry = "",
        eyeColour = eyeColour ?: "",
        hairColour = hairColour ?: "",
        wand = Wand(
            wood = wand?.wood ?: "",
            core = wand?.core ?: "",
            length = wand?.lenght ?: 0.0
        ),
        patronus = patronus ?: "",
        hogwartsStudent = hogwartsStudent ?: false,
        hogwartsStaff = hogwartsStaff ?: false,
        actor = actor ?: "",
        alternateActors = alternateActors ?: emptyList(),
        alive = alive ?: false,
        image = image ?: "",
    )
}
```
