## `1. Inyectar Dependencias en build.gradle`
*(VER APARTADO DEPENDENCIAS)*

## `2. Modelo Datos Local`
Crearemos modelos de datos para guardarlos en local.
```kotlin
@Entity(tableName = "characters")
data class CharacterLocal(
    @PrimaryKey val id: String,
    @ColumnInfo(name = "name") val name: String,
    @ColumnInfo(name = "alternateNames") val alternateNames: List<String>?,
    @ColumnInfo(name = "species") val species: String?,
    @ColumnInfo(name = "gender") val gender: String?,
    @ColumnInfo(name = "house") val house: String?,
    @ColumnInfo(name = "dateOfBirth") val dateOfBirth: String?,
    @ColumnInfo(name = "yearOfBirth") val yearOfBirth: Int?,
    @ColumnInfo(name = "wizard") val wizard: Boolean?,
    @ColumnInfo(name = "ancestry") val ancestry: String?,
    @ColumnInfo(name = "eyeColour") val eyeColour: String?,
    @ColumnInfo(name = "hairColour") val hairColour: String?,
    @ColumnInfo(name = "wand") val wand: WandLocal?,
    @ColumnInfo(name = "patronus") val patronus: String?,
    @ColumnInfo(name = "hogwartsStudent") val hogwartsStudent: Boolean?,
    @ColumnInfo(name = "hogwartsStaff") val hogwartsStaff: Boolean?,
    @ColumnInfo(name = "actor") val actor: String?,
    @ColumnInfo(name = "alternateActors") val alternateActors: List<String>?,
    @ColumnInfo(name = "alive") val alive: Boolean?,
    @ColumnInfo(name = "image") val image: String?
)

data class WandLocal(
    val wood: String?,
    val core: String?,
    val length: Double?
)
```

Como el modelo tiene otro modelo dentro y también contiene listas de `String`, para poder guardarlo en **Room**, hay que crear un conversor a `String` y guardarlo como una cadena:
```kotlin
class Converters {
    @TypeConverter
    fun fromListString(value: List<String>?): String? {
        return value?.joinToString(",")
    }

    @TypeConverter
    fun toListString(value: String?): List<String>? {
        return value?.split(",")
    }

    @TypeConverter
    fun fromWandLocal(value: WandLocal?): String? {
        return value?.let { "${it.wood},${it.core},${it.length}" }
    }

    @TypeConverter
    fun toWandLocal(value: String?): WandLocal? {
        if (value == null) return null
        val parts = value.split(",")
        return WandLocal(parts[0], parts[1], parts[2].toDouble())
    }
}
```

## `3. DAO`
Crearemos un **DAO** que se encargará de las consultas a la base de datos.
```kotlin
@Dao
interface CharacterDao {

    @Query("SELECT * FROM characters")
    suspend fun getCharacters(): List<CharacterLocal>

    @Insert(onConflict = OnConflictStrategy.REPLACE)
    suspend fun insertCharacters(characters: List<CharacterLocal>)

    @Query("SELECT * FROM characters WHERE name = :name" )
    suspend fun getCharacterByName(name: String): List<CharacterLocal>
}
```

## `4. DATABASE`
Crearemos la base de datos en sí, donde se controlan las versiones y donde se agrega el **Converter** creado anteriormente.
```kotlin
@Database(entities = [CharacterLocal::class], version = 1, exportSchema = false)
@TypeConverters(Converters::class)
abstract class CharacterDatabase : RoomDatabase() {
    abstract fun characterDao(): CharacterDao
}
```

## `5. DATABASEMODULE`
Como ya estamos trabajando con **HILT**, vamos a crear un `DatabaseModule`, que será el encargado de proveernos de ese framework con todo lo que necesitamos.  
Debemos proveer un **Database** y un **DAO**:
```kotlin
@Module
@InstallIn(SingletonComponent::class)
class DatabaseModule {

    @Provides
    @Singleton
    fun providesDatabase(@ApplicationContext context: Context): CharacterDatabase {
        return Room.databaseBuilder(
            context,
            CharacterDatabase::class.java,
            "character_database"
        ).build()
    }

    @Provides
    fun providesCharacterDao(database: CharacterDatabase) = database.characterDao()
}
```

### `6. LOCALDATASOURCE`
Ahora que ya tenemos la capa de **Framework** de Room creada, podemos seguir con el proceso de capas ya visto.  

- Primero crearemos una **interface** de comunicación en la capa **DATA**.
```kotlin
interface CharacterLocalDataSource {
    suspend fun getCharacters(): List<CharacterLocal>
    suspend fun insertCharacters(characters: List<CharacterLocal>)
    suspend fun getCharacterByName(name: String): List<CharacterLocal>
}
```

- En la capa **Framework** realizaremos la implementación para completar la capa:
```kotlin
class CharacterLocalDataSourceImpl @Inject constructor(
    private val characterDao: CharacterDao
): CharacterLocalDataSource {

    override suspend fun getCharacters(): List<CharacterLocal> {
        return characterDao.getCharacters()
    }

    override suspend fun insertCharacters(characters: List<CharacterLocal>) {
        characterDao.insertCharacters(characters)
    }

    override suspend fun getCharacterByName(name: String): List<CharacterLocal> {
        return characterDao.getCharacterByName(name)
    }
}
```

### `7. Modificar Repositorio`
- Inyectamos el **LocalDataSource** y modificamos los métodos del **Repositorio** para que consulte primero localmente.
- En caso de no tener datos en local, se realizará la consulta en **Remoto** y se guardará en **Local**.
```kotlin
class CharacterRepositoryImpl @Inject constructor(
    private val characterRemoteDataSource: CharacterRemoteDataSource,
    private val characterLocalDataSource: CharacterLocalDataSource
): CharacterRepository {
    override suspend fun getCharacters(): List<Character>
    {
        val localCharacters = characterLocalDataSource.getCharacters()
        if (localCharacters.isNotEmpty()) {
            return localCharacters.map { it.toDomainModel() }
        } else {
            val remoteCharacters = characterRemoteDataSource.getCharacters().map { it.toLocalModel() }
            characterLocalDataSource.insertCharacters(remoteCharacters)
            return characterLocalDataSource.getCharacters().map { it.toDomainModel() }
        }
    }
}
```

### 8. Uso de `Mappers`
En esta parte necesitamos **Mappers** para poder hacer la transformación entre **Local** y **Remoto** hacia el modelo **Domain**.
```kotlin
private fun CharacterRemote.toLocalModel(): CharacterLocal {
    return CharacterLocal(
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
        wand = WandLocal(
            wood ="",
            core = "",
            length = 0.0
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

```kotlin
private fun CharacterLocal.toDomainModel(): Character {
    return Character(
        id = id,
        name = name,
        alternateNames = emptyList(),
        species = species ?: "",
        gender = gender ?: "",
        house = house ?: "",
        dateOfBirth = dateOfBirth ?: "",
        yearOfBirth = yearOfBirth ?: 0,
        wizard = wizard ?: false,
        eyeColour = eyeColour ?: "",
        hairColour = hairColour ?: "",
        wand = wand?.toDomainModel() ?: Wand("", "", 0.0),
        patronus = patronus ?: "",
        hogwartsStudent = hogwartsStudent ?: false,
        hogwartsStaff = hogwartsStaff ?: false,
        actor = actor ?: "",
        alternateActors = alternateActors ?: emptyList(),
        alive = alive ?: false,
        image = image ?: ""
    )
}
```

