## **CREACIÓN DE LA CAPA UI**

En esta capa tenemos varios puntos a tratar:
- ViewModels
- Screen
- Navegation

## `1-VIEWMODELS`
En el viewModel vamos a tener 2 partes:

1- Comunicacion con el UseCase

2- Variable StateFlow para controlar el estado de la pantalla

```kotlin
class CharacterViewModel: ViewModel() {
    
    private val useCase = FetchAllCharacterUseCase()

    private val _uiState: MutableStateFlow<UiState> = MutableStateFlow(UiState())
    val uiState: StateFlow<UiState> get() = _uiState

    data class UiState(
        val isLoading: Boolean = false,
        val characters: List<Character> = emptyList()
    )

    init {
        getCharacters()
    }

    private fun getCharacters() {
        _uiState.value = UiState(isLoading = true)
        viewModelScope.launch {
            _uiState.value = UiState(characters = useCase.invoke(), isLoading = false)
        }
    }
}
```

## `2-SCREENS`
Desde la Screen contactaremos con la variable de estado del `ViewModel` para manejar la vista y pasarle los datos necesarios.
```kotlin
@Composable
fun CharacterScreen(
    characterViewModel: CharacterViewModel = hiltViewModel()
){

    val uiState = characterViewModel.uiState.collectAsState()

    ScreenAppTheme {
        Scaffold { padding ->
            if (uiState.value.isLoading) {
                CircularProgressIndicator(modifier = Modifier.padding(padding))
            } else {
                CharacterList(
                    characters = uiState.value.characters,
                    modifier = Modifier.padding(padding)
                )
            }
        }

    }
}
````

En el codigo anterior podemos ver que tenemos una variable 'uiState' que escucha el estado de la variable creada en el viewModel.

Tambien tenemos un ScreenAppTheme que no deha de ser el Theme de las pantallas que tenemos en un composable aparte.

Y tenemos un CharacterList, que en ella hemos definido la pantalla en Compose que nos va a pintar el listado de characters.


#### `CharacterList`
```kotlin
@Composable
fun CharacterList(characters: List<Character>?, modifier: Modifier = Modifier) {
    LazyVerticalGrid(
        columns = GridCells.Fixed(2),
        verticalArrangement = Arrangement.spacedBy(16.dp),
        horizontalArrangement = Arrangement.spacedBy(16.dp),
    ) {
        items(characters ?: emptyList()) { character ->
            CharacterItem(
                character = character,
                modifier = modifier,
                onClick = {}
            )
        }
    }
}
```

#### `CharacterItem`
```kotlin
@Composable
fun CharacterItem(character: Character, modifier: Modifier = Modifier, onClick: () -> Unit) {
    Card(
        elevation = CardDefaults.cardElevation(8.dp),
        modifier = modifier
            .padding(8.dp)
            .clip(MaterialTheme.shapes.medium)
            .border(1.dp, Color.LightGray, MaterialTheme.shapes.medium),
        onClick = onClick
    ) {
        Column(
            horizontalAlignment = Alignment.CenterHorizontally,
            verticalArrangement = Arrangement.Center
        ) {
            AsyncImage(
                model = character.image,
                contentDescription = character.name,
                contentScale = ContentScale.Crop,
                modifier = modifier
                    .fillMaxWidth()
                    .aspectRatio(2 / 3f)
                    .clip(MaterialTheme.shapes.medium)
            )
            Text(
                text = character.name,
                style = MaterialTheme.typography.titleSmall,
                maxLines = 1,
                modifier = modifier.padding(8.dp)
            )
        }
    }
}
```

#### `ScreenAppTheme`
```kotlin
@Composable
fun ScreenAppTheme(content: @Composable () -> Unit) {
    HarryPotterComposeTheme {
       Surface(
           modifier = Modifier.fillMaxSize(),
           color = MaterialTheme.colorScheme.background,
           content = content
       )
    }
}
```

### `NAVIGATION`
Vease apartado Navigation