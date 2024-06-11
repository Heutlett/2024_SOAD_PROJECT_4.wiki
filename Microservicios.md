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

#### Endpoint
http://192.168.49.2:30019/obtener-menu

#### Entrada
No tiene entradas.

#### Salida
La salida es un json con la siguiente estructura.

```
{"data": {"types": [{"id": 1, "name": "MainCourse"}, {"id": 2, "name": "Drink"}, {"id": 3, "name": "Dessert"}], "MainCourses": [{"id": 1, "name": "Pizza Margarita"}, {"id": 2, "name": "Spaghetti Carbonara"}, {"id": 3, "name": "Lasagna"}, {"id": 4, "name": "Chicken Alfredo"}, {"id": 5, "name": "Beef Wellington"}, {"id": 6, "name": "Sushi"}, {"id": 7, "name": "Burger"}, {"id": 8, "name": "Risotto"}, {"id": 9, "name": "Pad Thai"}, {"id": 10, "name": "Tacos"}, {"id": 11, "name": "Paella"}, {"id": 12, "name": "Fish and Chips"}, {"id": 13, "name": "Pho"}, {"id": 14, "name": "Curry"}, {"id": 15, "name": "Fajitas"}, {"id": 16, "name": "Pasta Carbonara"}, {"id": 17, "name": "Steak"}, {"id": 18, "name": "Roast Chicken"}, {"id": 19, "name": "Sushi"}], "Drinks": [{"id": 41, "name": "Mojito"}, {"id": 42, "name": "Margarita"}, {"id": 43, "name": "Martini"}, {"id": 44, "name": "Cosmopolitan"}, {"id": 45, "name": "Gin and Tonic"}, {"id": 46, "name": "Pina Colada"}, {"id": 47, "name": "Daiquiri"}, {"id": 48, "name": "Tequila Sunrise"}, {"id": 49, "name": "Bloody Mary"}, {"id": 50, "name": "Mai Tai"}, {"id": 51, "name": "Old Fashioned"}, {"id": 52, "name": "White Russian"}, {"id": 53, "name": "Long Island Iced Tea"}, {"id": 54, "name": "Singapore Sling"}, {"id": 55, "name": "Moscow Mule"}, {"id": 56, "name": "Margarita"}, {"id": 57, "name": "Gin and Tonic"}, {"id": 58, "name": "Martini"}, {"id": 59, "name": "Sangria"}, {"id": 60, "name": "Negroni"}], "Desserts": [{"id": 21, "name": "Tiramisu"}, {"id": 22, "name": "Cheesecake"}, {"id": 23, "name": "Chocolate Fondant"}, {"id": 24, "name": "Apple Pie"}, {"id": 25, "name": "Creme Brulee"}, {"id": 26, "name": "Banoffee Pie"}, {"id": 27, "name": "Panna Cotta"}, {"id": 28, "name": "Key Lime Pie"}, {"id": 29, "name": "Red Velvet Cake"}, {"id": 30, "name": "Cannoli"}, {"id": 31, "name": "Baklava"}, {"id": 32, "name": "Pavlova"}, {"id": 33, "name": "Cupcakes"}, {"id": 34, "name": "Chocolate Mousse"}, {"id": 35, "name": "Gelato"}, {"id": 36, "name": "Creme Brulee"}, {"id": 37, "name": "Tiramisu"}, {"id": 38, "name": "Chocolate Cake"}, {"id": 39, "name": "Apple Crisp"}, {"id": 40, "name": "Peach Cobbler"}]}, "status": 200, "message": "Menu obtenido correctamente"}
```

## Recomendaciones

### [GET] Obtener recomendacion

Este microservicio se encarga de devolver recomendaciones de comidas al usuario en base a una o dos comidas ingresadas por el usuario.

#### Endpoint
http://192.168.49.2:30020/obtener-recomendacion?dish1=1&dish2=41

#### Entradas
Las entradas son dos query paramas, el parametro dish1 es requerido y dish2 es opcional, a continuacion su estructura.

`dish1: int`
`dish2: int`

#### Salida
La salida es un json con la siguiente estructura.

```
{
    "data": {
        "Main_Dish": "Pizza Margarita",
        "Drink": "Mojito",
        "Dessert": "Tiramisu"
    },
    "status": 200,
    "message": "Recomendacion encontrada"
}
```

## Calendario

### [GET] Obtener calendario

Este microservicio se encarga de devolver al usuario el calendario con las reservaciones actuales del restaurante.

#### Endpoint
http://192.168.49.2:30021/obtener-calendario?date=2024-10-04&start_time=12:00:00&restaurant_id=1

#### Entradas
Las entradas son tres query params requeridos y tienen la siguiente estructura.

`date: date: YYYY-DD-MM`
`start_time: date: HH:mm:ss`
`restaurant_id: int`

#### Salida

```
{
    "data": {
        "available_tables": [
            {
                "Chairs": 1,
                "Table_ID": 2
            },
            {
                "Chairs": 1,
                "Table_ID": 3
            },
            {
                "Chairs": 1,
                "Table_ID": 4
            },
            {
                "Chairs": 1,
                "Table_ID": 5
            },
            {
                "Chairs": 1,
                "Table_ID": 6
            },
            {
                "Chairs": 1,
                "Table_ID": 7
            },
            {
                "Chairs": 1,
                "Table_ID": 8
            },
            {
                "Chairs": 1,
                "Table_ID": 9
            },
            {
                "Chairs": 1,
                "Table_ID": 10
            }
        ]
    },
    "message": "Mesas disponibles obtenidas correctamente.",
    "status": 200
}
```

## Reservaciones

### [POST] Crear reserva
Este microservicio se encarga de crear una nueva reserva para un restaurante en específico.

#### Endpoint
http://192.168.49.2:30010/crear-reserva

#### Entrada
La entrada es un json en el body con la siguiente estructura.

```
{
    "data":{
        "method":"crear-reserva",
        "token":"eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImNsaWVudDEiLCJwYXNzd29yZCI6ImNsaWVudDEiLCJleHAiOjE3MTgxMjgzMTJ9.itMSPJZ0czidoWWqGGwbQ0c3VxQ52iFk84ftakleqwE",
        "restaurant_id":1,
        "number_of_people": 2,
        "reservation_date": "2024-12-04",
        "start_time":"12:00:00",
        "selected_tables":[
            1
        ]
    }
}
```

#### Salida
La salida es un json con la siguiente estructura.
```
{
    "data": "",
    "message": "Reserva creada con éxito",
    "status": 200
}
```

### [PUT] Editar reserva
Este microservicio se encarga de editar una reserva existente en un restaurante en específico.

#### Endpoint
http://192.168.49.2:30012/editar-reserva

#### Entrada
La entrada es un json en el body con la siguiente estructura.

```
{
    "data":{
        "method":"editar-reserva",
        "token":"eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImNsaWVudDEiLCJwYXNzd29yZCI6ImNsaWVudDEiLCJleHAiOjE3MTgxMjkwNjl9.HQIyojA_02Y-Juv2jkJk5p1AyRlooXaw_9Jv_h7kELs",
        "reservation_id":10,
        "restaurant_id": 1,
        "number_of_people": 3,
        "reservation_date": "2024-12-04",
        "start_time":"12:00:00",
        "selected_tables":[
            2
        ]
    }
}
```

#### Salida
La salida es un json con la siguiente estructura.
```
{
    "message": "Reserva editada con éxito"
}
```

### [DELETE] Eliminar reserva
Este microservicio se encarga de eliminar una reserva existente en un restaurante en específico.

#### Endpoint
http://192.168.49.2:30013/eliminar-reserva

#### Entrada
La entrada es un json en el body con el siguiente formato.

```
{
    "data":{
        "method": "eliminar-reserva",
        "token":"eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImNsaWVudDEiLCJwYXNzd29yZCI6ImNsaWVudDEiLCJleHAiOjE3MTgxMjkzMDF9.EbuJStSGgqzO28t5ztB0ai3KKxYsFecyDrzgs_SO08k",
        "reservation_date":"2024-12-04",
        "reservation_id": 10,
        "restaurant_id":1,
        "start_time":"12:00:00"
    }
}
```

#### Salida
```
{
    "message": "Reserva eliminada",
    "status": "200"
}
```

### [GET] Obtener reserva puntual
Este microservicio se encarga de devolver la información de una reservación específica.

#### Endpoint
http://192.168.49.2:30016/obtener-reserva/?reservation_id=3

#### Entrada
La entrada es un query param requerido con la siguiente estructura.
`reservation_id: int`

#### Salida
La salida es un json con la siguiente estructura.
```
{
    "data": [
        {
            "Date_Reserved": "2021-12-01",
            "End_Time": "17:00:00",
            "Number_Of_People": 6,
            "Reservation_ID": 3,
            "Restaurant_ID": 1,
            "Start_Time": "15:00:00",
            "Username": "client1"
        }
    ],
    "message": "Reserva encontrada",
    "status": 200
}
```

### [GET] Obtener reservas futuras
Este microservicio se encarga de devolver las reservaciones futuras en base a una fecha.

#### Endpoint
http://192.168.49.2:30017/obtener-reserva/?time=futuras&token=eyJhbGci...

#### Entrada
Las entradas son dos query params requeridos y tienen la siguiente estructura.

`time: string: futuras`
`token: string: token del usuario`

#### Salida
La salida es un json con la siguiente estructura.
```
{
    "data": [
        {
            "Date_Reserved": "2024-10-04",
            "End_Time": "14:00:00",
            "Number_Of_People": 2,
            "Reservation_ID": 6,
            "Restaurant_ID": 1,
            "Start_Time": "12:00:00",
            "User_ID": "client1"
        },
        {
            "Date_Reserved": "2024-11-04",
            "End_Time": "14:00:00",
            "Number_Of_People": 2,
            "Reservation_ID": 7,
            "Restaurant_ID": 1,
            "Start_Time": "12:00:00",
            "User_ID": "client1"
        },
        {
            "Date_Reserved": "2024-10-04",
            "End_Time": "14:00:00",
            "Number_Of_People": 2,
            "Reservation_ID": 8,
            "Restaurant_ID": 1,
            "Start_Time": "12:00:00",
            "User_ID": "client1"
        },
        {
            "Date_Reserved": "2024-11-04",
            "End_Time": "14:00:00",
            "Number_Of_People": 2,
            "Reservation_ID": 9,
            "Restaurant_ID": 1,
            "Start_Time": "12:00:00",
            "User_ID": "client1"
        }
    ]
}
```

### [GET] Obtener reservas pasadas
Este microservicio se encarga de devolver las reservaciones pasadas en base a una fecha.

#### Endpoint
http://192.168.49.2::30015/obtener-reserva/?time=pasadas&token=eyJhbGciOiJ...

#### Entrada
Las entradas son dos query params requeridos y tienen la siguiente estructura.

`time: string: pasadas`
`token: string: token del usuario`

#### Salida
La salida es un json con la siguiente estructura.

```
{  "data": [
    {
      "Date_Reserved": "2021-12-01",
      "End_Time": "20:00:00",
      "Number_Of_People": 4,
      "Reservation_ID": 1,
      "Restaurant_ID": 1,
      "Start_Time": "18:00:00",
      "User_ID": "client1"
    },
    {
      "Date_Reserved": "2021-12-01",
      "End_Time": "18:00:00",
      "Number_Of_People": 2,
      "Reservation_ID": 2,
      "Restaurant_ID": 1,
      "Start_Time": "16:00:00",
      "User_ID": "client1"
    }
  ]
}
```

### [GET] Obtener todas las reservas
Este microservicio se encarga de devolver todas las reservaciones pasadas y futuras.

#### Endpoint
http://192.168.49.2:30014/obtener-reserva/?time=all

#### Entrada
La entrada es un query param requerido y tiene la siguiente estructura.

`time: string: all`

#### Salida
La salida es un json con la siguiente estructura.

```
{
    "data": [
        {
            "Date_Reserved": "2024-10-04",
            "End_Time": "14:00:00",
            "Number_Of_People": 2,
            "Reservation_ID": 6,
            "Restaurant_ID": 1,
            "Start_Time": "12:00:00",
            "User_ID": "client1"
        },
        {
            "Date_Reserved": "2024-11-04",
            "End_Time": "14:00:00",
            "Number_Of_People": 2,
            "Reservation_ID": 7,
            "Restaurant_ID": 1,
            "Start_Time": "12:00:00",
            "User_ID": "client1"
        },
        {
            "Date_Reserved": "2024-10-04",
            "End_Time": "14:00:00",
            "Number_Of_People": 2,
            "Reservation_ID": 8,
            "Restaurant_ID": 1,
            "Start_Time": "12:00:00",
            "User_ID": "client1"
        },
        {
            "Date_Reserved": "2024-11-04",
            "End_Time": "14:00:00",
            "Number_Of_People": 2,
            "Reservation_ID": 9,
            "Restaurant_ID": 1,
            "Start_Time": "12:00:00",
            "User_ID": "client1"
        }
    ]
}
```

## Chatbot de retroalimentacion

### [GET] Feedback chatbot

Este microservicio se encarga de recibir retroalimentación por parte del usuario y responder mediante el uso de un chatbot de google cloud.

#### Endpoint
http://192.168.49.2:30022/feedback-chatbot?texto=Estoyalegre

#### Entrada
La entrada es un query param requerido de minimo 5 caracteres y tiene la siguiente estructura.

`texto: string`

#### Salida
La salida es un json con la siguiente estructura.

```
{
    "data": "That's wonderful to hear! We're glad you enjoyed your experience.",
    "message": "OK",
    "status_code": 200
}
```