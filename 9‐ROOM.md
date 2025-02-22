## `1. Inyectar Dependencias en build.gradle`
*(VER APARTADO DEPENDENCIAS)*

##` 2. Modelo Datos Local`
Crearemos modelos de datos para guardarlos en local.


Como el modelo tiene otro modelo dentro y también contiene listas de `String`, para poder guardarlo en **Room**, hay que crear un conversor a `String` y guardarlo como una cadena.

### 3. Crear DAO
Crearemos un **DAO** que se encargará de las consultas a la base de datos.

### 4. Crear `DATABASE`
Crearemos la base de datos en sí, donde se controlan las versiones y donde se agrega el **Converter** creado anteriormente.

### 5. Crear `DATABASEMODULE`
Como ya estamos trabajando con **HILT**, vamos a crear un `DatabaseModule`, que será el encargado de proveernos de ese framework con todo lo que necesitamos.  
Debemos proveer un **Database** y un **DAO**:

### 6. Crear `LOCALDATASOURCE`
Ahora que ya tenemos la capa de **Framework** de Room creada, podemos seguir con el proceso de capas ya visto.  

- Primero crearemos una **interface** de comunicación en la capa **DATA**.
- En la capa **Framework** realizaremos la implementación para completar la capa.

### 7. Modificar Repositorio
- Inyectamos el **LocalDataSource** y modificamos los métodos del **Repositorio** para que consulte primero localmente.
- En caso de no tener datos en local, se realizará la consulta en **Remoto** y se guardará en **Local**.

### 8. Uso de `Mappers`
En esta parte necesitamos **Mappers** para poder hacer la transformación entre **Local** y **Remoto** hacia el modelo **Domain**.
