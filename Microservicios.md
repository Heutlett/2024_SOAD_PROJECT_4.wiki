Tal como se mencionó en el proceso de diseño, existen distintos micro-servicios para la aplicación. Los micro-servicios relacionados serían: el restaurante interactivo, que corresponde a la aplicación visual del cliente. El gestor de recomendaciones, encargado de recomendar al usuario un menú según una o dos selecciones del menú. El gestor de reservaciones, encargado de mantener el orden y control de las reservaciones en el restaurante.Finalmente, el gestor de retroalimentación, encargado de generar un texto basándonos en el sentimiento del usuario. Como forman una parte tan integral de la aplicación se describe que necesita como utilizarlos y qué podemos esperar en el retorno.

# Estructura de Salida
Las estructuras de salida se estandarizaron hasta cierto punto, pues cada micro-servicio debe devolver datos distintos, pero se estructuran de la misma forma. Esto hace referencia a que todos los micro-servicios devuelven un Json con el siguiente formato. 

    "status_code": #numero,
    "message": #texto,
    "data": #datos

El valor de data es susceptible a cambios dependiendo del tipo de solicitud y micro-servicio. Esto se verá a mayor detalle en la siguiente sección.

# Microservicios
A continuación, se detalla cada uno de los microservicios, es importante mencionar que los microservicios se agrupan por categoria, sin embargo, cada uno es un microservicio aparte y tiene una unica responsabilidad, no debe confundirse y pensar que cada categoria tiene todos los endpoints que la conforman, esto es meramente para ordenarlos.

## Usuarios

### [POST] Crear usuario
Este microservicio se encarga de crear un nuevo usuario y añadirlo a la base de datos.

#### Endpoint
http://192.168.49.2:30004/crear-usuario

#### Entrada
La entrada es un json en el body del request con la siguiente estructura.

```
{
    "data":{
        "username": "gato",
        "password": "soa",
        "first_name": "Jimena",
        "last_name1": "Leon",
        "last_name2": "Huertas",
        "security_question": "Color favorito?",
        "security_answer": "Verde",
        "method": "crear-usuario"
    }
}
```

#### Salida
La salida es un json con la siguiente estructura.

```
{
    "mensaje": "Usuario creado exitosamente"
}
```

### [GET] Verificar usuario
Este microservicio se encarga de verificar si el token de el usuario es valido y no ha expirado, ademas extrae los datos del usuario del token.

#### Endpoint
http://192.168.49.2:30006/verificar-usuario?token=eyJhbGciOi...

#### Entrada
La entrada es un query param requerido con la siguiente estructura.

`token: string`

#### Salida
La salida es un json con la siguiente estructura.
```
{
    "message": "Usuario [('client1', '1917E33407C28366C8E3B975B17E7374589312676B90229ADB4CE6E58552E223', 'Fulana', 'Perez', 'Gonzalez', 'What is your favorite color?', 'EC7D56A01607001E6401366417C5E2EB00FFA0DF17CA1A9A831E0B32C8F11BF7')] encontrado",
    "status": 200
}
```

### [GET] Obtener usuario
Este microservicio se encarga de generar el token del usuario a partir de sus credenciales.

#### Endpoint
http://192.168.49.2:30018/obtener-usuario?username=client1&password=client1

#### Entradas
Las entradas son dos query params requeridos con la siguiente estructura.

`username: string`
`password: string` 

#### Salida
La salida es un json con la siguiente estructura.

```
{
    "message": "Usuario encontrado y token generado.",
    "status": 200,
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImNsaWVudDEiLCJwYXNzd29yZCI6ImNsaWVudDEiLCJleHAiOjE3MTgxMjYzMzV9.3YypQ412e3bBK2fB7O2sYmXn3mjngrqCTSYD_C9rF_c",
    "type": "client"
}
```

### [PUT] Cambiar contraseña

Este microservicio se encarga de cambiar la contraseña del usuario y actualizarla en la base de datos.

#### Endpoint
http://192.168.49.2:30007/cambiar-contrasena

#### Entrada
La entrada es un json en el body con la siguiente estructura.

```
{
    "data":{
        "method": "cambiar-contrasena",
        "username": "gato",
        "new_password": "client1",
        "security_answer":"Verde"
    }
}
```

#### Salida
La salida es un json con la siguiente estructura.

```
{
    "message": "La contrasena del usuario gato ha sido cambiada.",
    "status": 200
}
```

## Menu

### [GET] Obtener menu

Este microservicio se encarga de devolver el menu del restaurante al usuario.

#### Endpoint:

#### Entradas:

#### Salidas:

## Recomendaciones

### [GET] Obtener recomendacion

Este microservicio se encarga de devolver recomendaciones de comidas al usuario en base a una o dos comidas ingresadas por el usuario.

#### Endpoint:

#### Entradas:

#### Salidas:

## Calendario

### [GET] Obtener calendario

Este microservicio se encarga de devolver al usuario el calendario con las reservaciones actuales del restaurante.

#### Endpoint:

#### Entradas:

#### Salidas:

## Reservaciones

### [POST] Crear reserva

Este microservicio se encarga de crear una nueva reserva para un restaurante en específico.

#### Endpoint:

#### Entradas:

#### Salidas:

### [PUT] Editar reserva

Este microservicio se encarga de editar una reserva existente en un restaurante en específico.

#### Endpoint:

#### Entradas:

#### Salidas:

### [DELETE] Eliminar reserva

Este microservicio se encarga de eliminar una reserva existente en un restaurante en específico.

#### Endpoint:

#### Entradas:

#### Salidas:

### [GET] Obtener reserva puntual

Este microservicio se encarga de devolver la información de una reservación específica.

#### Endpoint:

#### Entradas:

#### Salidas:

### [GET] Obtener reservas futuras

Este microservicio se encarga de devolver las reservaciones futuras en base a una fecha.

#### Endpoint:

#### Entradas:

#### Salidas:

### [GET] Obtener reservas pasadas

Este microservicio se encarga de devolver las reservaciones pasadas en base a una fecha.

#### Endpoint:

#### Entradas:

#### Salidas:

### [GET] Obtener todas las reservas

Este microservicio se encarga de devolver todas las reservaciones pasadas y futuras.

#### Endpoint:

#### Entradas:

#### Salidas:

## Chatbot de retroalimentacion

### [GET] Feedback chatbot

Este microservicio se encarga de recibir retroalimentación por parte del usuario y responder mediante el uso de un chatbot de google cloud.

#### Endpoint:

#### Entradas:

#### Salidas: