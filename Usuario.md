# Usuario
El objeto `Usuario` representa un usuario dentro del sistema, incluyendo al usuario activo. 

## Propiedades

### uid : String
El id del usuario activo dentro del sistema de autenticación. Este valor es `undefined` para todos los demás usuarios.

### estaEnLinea : Boolean
Indica si el usuario está actualmente haciendo uso del sistema

### fechaRegistro : Date
Fecha en que se creo el usuario

### idUsuario : String
Identificador del usuario (e.g., @appleseed) dentro del sistema. 

**Nota: No es el mismo que el uid**

### nombre : String
Nombre completo del usuario

### privilegios : Enum
Indica los privilegios para ejecutar ciertos comandos dentro del sistema. Puede ser
* **Alumno**
* **Profesor** Tiene la capacidad de crear grupos, asignar tareas y calificar entregas
* **Administrador** Tiene acceso completo al sistema

### puntaje : Number
Indica la cantidad de puntos que ha acumulado el usuario tras usar el sistema. 

### photoURL : String
URL de la foto de perfil del usuario

### listasSeguidas : Array < Referencia de documento de Firebase >
Referencia a los documentos de todas las listas que sigue el usuario, incluyendo aquellas de su autoría.

### ref : Referencia de documento de Firebase
Hace referencia al documento en Firestore en el que están almacenados los datos del usuario. 

## Métodos

### push() : Promise
Por razones de seguridad, los cambios al objeto no se ven inmediatamente reflejados en Firestore. Para ello, se llama a este método.

Guarda la información en el documento correspondiente en Firestore. 

Si no existe ningún documento, crea uno con el nombre de la propiedad `uid`.

Si no existe ningún documento, y `uid == undefined`, crea uno nuevo con un nombre aleatorio.

### seguirListaProblemas( ListaProblemas ) : void
Agrega una lista de problemas a las seguidas por el usuario.

### dejarDeSeguirListaProblemas( ListaProblemas ) : void
Elimina una lista de problemas de las seguidas por el usuario. 
Este método no realiza nada si la lista fue creada por el usuario. 

### getListasProblemas() : Array < ListaProblemas >
Devuelve una arreglo de objetos `ListaProblemas` con todas las listas de problemas que sigue el usuario.
