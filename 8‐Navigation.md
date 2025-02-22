## **NAVIGATION**
Explicamos cómo utilizar la navegación en **Jetpack Compose**.

### `1. Inyectar Dependencias en build.gradle`
*(VER APARTADO DEPENDENCIAS)*

### `2. Crear NavDestination`
Este archivo utiliza **Json Serialization** y nos servirá para nombrar las diferentes pantallas.
```kotlin
import kotlinx.serialization.Serializable

@Serializable
object Home

@Serializable
object Character
```

### `3. Crear Composable Navigation`
En este archivo utilizaremos el `NavHost` y el `NavController` para gestionar el flujo de navegación.
```kotlin
@Composable
fun Navigation() {

    val navController = rememberNavController()

    NavHost(navController = navController, startDestination = Home) {

        composable<Home> {
            HomeScreen(
                onButtonClick = { navController.navigate(Character) }
            )
        }

        composable<Character> {
            CharacterScreen()
        }
    }
}
```

Por último, en el `MainActivity` le pasamos este composable.
```kotlin
@AndroidEntryPoint
class MainActivity : ComponentActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            Navigation()
        }
    }
}
```
