# Login
Contiene todos los métodos necesarios para manejar la autenticación e identificación de usuarios.

## crearUsuario
Crea un nuevo usuario en el sistema
```js
await crearUsuario({email, password, nombre, idUsuario, photoURL})
```

## iniciarSesion
Autentica al usuario con correo y contraseña
```js
await iniciarSesion({email, password})
```

## cerrarSesion
Cierra la sesión y redirige a la página de inicio de sesión
```js
await cerrarSesion()
```

## requerirInicio
Debe usarse en todas las páginas que requieran que el usuario esté autenticado. De no estarlo, redirige a la página de inicio de sesión
```js
await requerirInicio()
```

## obtenerUsuarioActual()
Devuelve el objeto `Usuario` del usuario actual. Este método es utilizado en el sistema para validar las interacciones del usuario.
```js
await obtenerUsuarioActual()
```

## usuarioActual : Usuario
En esta propiedad se almacena el usuario actual. Sin embargo, no debe llamarse directamente, ya que puede mutarse, significando un riesgo de seguridad. Para obtener el usuario actual, debe llamarse la función `obtenerUsuarioActual`