Tal como se mencionó en el proceso de diseño, existen distintos micro-servicios para la aplicación. Los micro-servicios relacionados serían: el restaurante interactivo, que corresponde a la aplicación visual del cliente. El gestor de recomendaciones, encargado de recomendar al usuario un menú según una o dos selecciones del menú. El gestor de reservaciones, encargado de mantener el orden y control de las reservaciones en el restaurante.Finalmente, el gestor de retroalimentación, encargado de generar un texto basándonos en el sentimiento del usuario. Como forman una parte tan integral de la aplicación se describe que necesita como utilizarlos y qué podemos esperar en el retorno.

# Estructura de Salida
Las estructuras de salida se estandarizaron hasta cierto punto, pues cada micro-servicio debe devolver datos distintos, pero se estructuran de la misma forma. Esto hace referencia a que todos los micro-servicios devuelven un Json con el siguiente formato. 

    "status_code": #numero,
    "message": #texto,
    "data": #datos

El valor de data es susceptible a cambios dependiendo del tipo de solicitud y micro-servicio. Esto se verá a mayor detalle en la siguiente sección.

# Microservicios

## Gestor de recomendaciones
Este Cloud Function está basado en una API HTTP, del cual solo contiene un tipo de solicitud definida, Get. 
### GET
Esta solicitud devuelve una recomendación de platillos del menú del restaurante en base a uno o dos platillos ingresados por el usuario.

### Endpoint
https://us-central1-soa-project3.cloudfunctions.net/obtener-recomendacion/?dish1=1

### Entrada
La consulta de las comidas que se desea realizar se va a hacer mediante el query del endpoint, los parámetros que se utilizan son los siguientes:
#### Parámetros Requeridos
* dish1: número entero entre 1 y 40 correspondiente al identificador de la comida/bebida/postre según el menú.
#### Parámetros Opcionales
* dish2: acepta entero entre 1 y 40 correspondiente al identificador de la comida/bebida/postre según el menú, debe ser diferente al platillo especificado en el parámetro dish1 y también debe ser de un tipo, consultar el menú.

### Salida

Ejemplos:

1. Entrada dish1 = 1

```
{
  "data": {
    "Main_Dish": "Pizza Margarita",
    "Drink": "Mojito",
    "Dessert": "Tiramisu"
  }
}
```


2. Entrada dish1 = 2, dish2 = 22

```
{
  "data": {
    "Main_Dish": "Spaghetti Carbonara",
    "Drink": "Margarita",
    "Dessert": "Cheesecake"
  }
}
```

## Gestor de reservaciones
Este Cloud Function está basado en una API HTTP, el cual contiene los tipos de request Get y Post.
### [GET] Obtener reservas
Esta solicitud devuelve los datos de reservas por cliente del restaurante.
### Endpoint
https://us-central1-soa-project3.cloudfunctions.net/obtener-reserva/?time=all
### Entrada
La consulta de reservaciones que se desea realizar se va a hacer mediante el query del endpoint, los parámetros que se utilizan son los siguientes:
#### Parámetros Requeridos
* time: cadena de texto que únicamente puede tomar el valor "pasadas", "futuras" o  "all", donde "pasadas" devuelve las reservaciones pasadas del cliente, "futuras" devuelve las reservaciones futuras del cliente y "all" devuelve todas las reservaciones de todos los clientes.
#### Parámetros Opcionales
* user_id: número entero positivo que hace referencia a un usuario registrado en el sistema, este parámetro es requerido cuando el parámetro time toma el valor de "pasadas" o "futuras" y su función es filtrar los resultados a un usuario en especifíco, cuando time toma el valor de "all" este parámetro no debe pasarse.
	
#### Salida
```
{
  "data": [
    {
      "Reservation_ID": 1,
      "User_ID": "client1",
      "Number_Of_People": 4,
      "Date_Reserved": "2021-12-01",
      "Start_Time": "18:00:00",
      "End_Time": "20:00:00"
    },
    {
      "Reservation_ID": 2,
      "User_ID": "client1",
      "Number_Of_People": 6,
      "Date_Reserved": "2021-12-01",
      "Start_Time": "16:00:00",
      "End_Time": "18:00:00"
    },
  ]
}
```

### [Post] Crear reserva

Esta solicitud crea una reserva para un cliente.
### Endpoint
https://us-central1-soa-project3.cloudfunctions.net/broker
### Entrada
La consulta de reservaciones que se desea realizar se va a hacer mediante el json del body del endpoint, el json tiene la siguiente forma:
#### Parámetros Requeridos
```
{
	"token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImNsaWVudDEiLCJwYXNzd29yZCI6ImNsaWVudDEiLCJleHAiOjE3MTU3MjE0NDB9.KEiDcKo9oIbRFfX_jwwyTCzWdlL6gIltVrBYKhQF4rc",
	"data": {
    	"method": "crear-reserva",
    	"number_of_people": "7",
    	"reservation_date": "2050-05-04",
    	"start_time": "16:00:00",
    	"selected_tables": [
        	5
    	]
	}
}
```	
#### Salida
```
{"response": "Reserva creada"}
```

### [Post] Editar reserva

Esta solicitud edita la reserva de un cliente.
### Endpoint
https://us-central1-soa-project3.cloudfunctions.net/broker
### Entrada
La edicion de reservaciones que se desea realizar se va a hacer mediante el json del body del endpoint, el json tiene la siguiente forma:
#### Parámetros Requeridos
```
{
	"token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImNsaWVudDEiLCJwYXNzd29yZCI6ImNsaWVudDEiLCJleHAiOjE3MTU3MTA1ODd9.Rin0Jgptv9jqTbarxW1W6j-zmYCqiloow4Bx9VTyVJw",
	"data": {
    	"method": "editar-reserva",
        "reservation_id" : "6",
    	"number_of_people": "8",
    	"reservation_date": "2050-05-04",
    	"start_time": "14:00:00",
    	"selected_tables": [
        	3
    	]
	}
}
```	
#### Salida
```
{"response": "Reserva editada"}
```

### [Post] Eliminar reserva

Esta solicitud elimina la reserva de un cliente.
### Endpoint
https://us-central1-soa-project3.cloudfunctions.net/broker
### Entrada
La eliminacion de reservaciones que se desea realizar se va a hacer mediante el json del body del endpoint, el json tiene la siguiente forma:
#### Parámetros Requeridos
```
{
	"token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImNsaWVudDEiLCJwYXNzd29yZCI6ImNsaWVudDEiLCJleHAiOjE3MTU3MjI3OTl9.FKxRYAdM0b3-OcwjnIp5Nwgbmkv25NESZy8HZ_td1oc",
	"data": {
    	"method": "eliminar-reserva",
        "reservation_id" : "6",
    	"reservation_date": "2050-05-04",
    	"start_time": "14:00:00"
	}
}
```	
#### Salida
```
{"response": "Reserva eliminada"}
```

## Gestor de calendario
Este Cloud Function está basado en una API HTTP, del cual solo contiene un tipo de solicitud definida, Get. 
### GET
Esta solicitud devuelve los datos de disponibilidad por día del restaurante.
### Endpoint
https://us-central1-soa-project3.cloudfunctions.net/obtener-calendario/?date=2050-05-04&start_time=13:00:00
### Entrada
La consulta del calendario que se desea realizar se va a hacer mediante el query del endpoint, los parámetros que se utilizan son los siguientes:
#### Parámetros Requeridos
* date: fecha que se desea consultar en el formato YYYY-MM-DD
* start_time: hora que se desea consultar en el formato HH:mm:ss
	
#### Salida

Ejemplo: parámetros de entrada, date=2050-05-04, start_time=13:00:00


```
{
  "data": {
    "available_tables": [
      {
        "Table_ID": 3,
        "Chairs": 2
      },
      {
        "Table_ID": 4,
        "Chairs": 8
      },
      {
        "Table_ID": 5,
        "Chairs": 4
      },
      {
        "Table_ID": 6,
        "Chairs": 6
      },
      {
        "Table_ID": 7,
        "Chairs": 2
      },
      {
        "Table_ID": 8,
        "Chairs": 8
      },
      {
        "Table_ID": 9,
        "Chairs": 4
      },
      {
        "Table_ID": 10,
        "Chairs": 6
      }
    ]
  },
  "status": 200,
  "message": "Calendario obtenido correctamente"
}
```


## Gestor de retroalimentación
Este Cloud Function está basado en una API HTTP, del cual solo contiene un tipo de solicitud definida, Get. 
### GET
Esta solicitud devuelve una respuesta basada en el sentimiento del texto de entrada. 
### Endpoint
https://us-central1-soa-project3.cloudfunctions.net/feedback-chatbot/?texto=Iamsohappy
### Entrada
La consulta de reservaciones que se desea realizar se va a hacer mediante el query del endpoint, los parámetros que se utilizan son los siguientes:
#### Parámetros Requeridos
* texto: cadena de texto con una longitud mnima de 6 caracteres

#### Salidas
Esta solicitud tiene 4 posibles respuestas.
1. Codigo 200:

Este código nos indica que todo se ejecutó correctamente. 

Ejemplos:

    {"data": "That's wonderful to hear! We're glad you enjoyed your experience."}

2. Codigo 400:

Este código nos indica que la entrada no es válida. Existen 2 casos, el texto de entrada tiene una longitud menor a 6 o no se logró encontrar un texto de entrada. 

Ejemplos:
    
    1. Texto de entrada tiene una longitud menor a 5
    {"data": "Texto debe tener al menos 5 caracteres"}

    2. No se logró encontrar un texto de entrada
    {"data": "Texto no encontrado"}

3. Codigo 404

Este código nos indica que el tipo de solicitud no existe.

Ejemplo:

    {"data": "Ruta no encontrada"}

## Gestor de Authenticación
Este Cloud Function está basado en una API HTTP, del cual solo contiene dos tipo de solicitud definida, Get y subscripciones por pub-sub.
### Get
#### Obtener-usuario

https://us-central1-soa-project3.cloudfunctions.net/obtener-usuario

Input: 
1. STRING:username existente
2. STRING:password encriptada con SHA256
Retorna: 
Debe retornar el token del usuario (string), un código 200 y un mensaje de confirmación. En caso de error, devuelve 400/401/404 dependiendo del error. 

#### Verificar-usuario

https://us-central1-soa-project3.cloudfunctions.net/verificar-usuario

Input: 
1. STRING:Un solo JWT token encriptado con nuestra llave segura.
Retorna: 
Debe retornar un código 200 y un mensaje de confirmación. En caso que la verificación falle retorna un error 400/401/404 dependiendo del error. Ya sea que el usuario no se logró encontrar el usuario en la base de datos, el token expiró o la llave secreta no hace match.

### Pub-sub
#### crear-usuario
input: 
```
{
        "method" : "crear-usuario",
        "username" : "client2",
        "password" : "hola",
        "first_name" : "Pepe",
        "last_name1" : "Rodriguez",
        "last_name2" : "Gonzalez",
        "security_question" : "What is your favorite color?",
        "security_answer" : "Blue"
}
```
retorna: nada

#### cambiar-contraseña
input:
 ```
{
        "method" : "cambiar-contrasena",
        "username" : "client1",
        "new_password" : "cifrado con sha256",
        "security_answer" : "Manzana"
}
```
retorna: nada
