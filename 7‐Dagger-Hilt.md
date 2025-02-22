## Pasos a seguir para inyectar DaggerHilt

### `1. CLASE `APP``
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

### 3. `VIEWMODELS`
Agregar la anotación de **Hilt** a los `ViewModels` y el `@Inject` para las dependencias.

### 4. `INJECT`
El `@Inject constructor` lo agregaremos tanto en el `UseCase`, `Repositorio` y `DataSource` para decirle que estamos inyectando por constructor a través de Hilt.

### 5. CREAMOS `NETWORKMODULE`
En esta parte se gestionará todo lo relacionado con Retrofit para poder inyectarlo de alguna manera, ya que no tenemos control sobre ello.  
Para eso creamos un `NetworkModule` que se va a encargar de proveernos de esos métodos de la parte de Retrofit.  
Una vez creado, podemos definir dentro las partes que necesitamos de Retrofit, de esta manera podemos eliminar el `ApiClient`.

### 6. CREAMOS `REMOTEMODULE`
Mismo caso para poder inyectar la parte de `DataSource` donde por cada interfaz nos devolverá la implementación.

### 7. CREAMOS `REPOSITORYMODULE`
Lo mismo para la parte de repositorios.

### 8. En las Screens
Por último, en las **Screens**, los `ViewModels` los anotamos de la siguiente manera:

Y de esta manera, el `Activity` ya nos queda totalmente limpio.