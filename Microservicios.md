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

### [GET] Verificar usuario

### [GET] Obtener usuario

### [PUT] Cambiar contraseña

## Menu

### [GET] Obtener menu

## Recomendaciones

### [GET] Obtener recomendacion

## Calendario

### [GET] Obtener calendario

## Reservaciones

### [POST] Crear reserva

### [PUT] Editar reserva

### [DELETE] Eliminar reserva

### [GET] Obtener reserva puntual

### [GET] Obtener reservas futuras

### [GET] Obtener reservas pasadas

### [GET] Obtener todas las reservas

## Chatbot de retroalimentacion

### [GET] Feedback chatbot