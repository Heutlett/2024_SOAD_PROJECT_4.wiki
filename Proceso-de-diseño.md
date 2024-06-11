El proceso que se siguió para el diseño del sistema de restaurantes utilizando microservicios fue descomponer los servicios que tenían multiples responsabilidad en microservicios con responsabilidad única. A continuación se muestra el diagrama de contexto del sistema, luego se detalla la descomposición de cada servicio en los microservicios resultantes y el uso de Minikube como herramienta de despliegue local, posteriormente se explica el uso del broker para la simplificación de la comunicación entre el frontend y el backend y finalmente se detallará la decisión tomada para la persistencia de datos.

# Diagrama de contexto
El siguiente diagrama nos da una visión general del sistema y cómo interactúan sus partes. Para empezar, existen 2 usuarios distintos, un cliente y un administrador. El flujo del sistema para el cliente es el siguiente, el usuario ingresara a la página web del restaurante, y solicitara ya sea una reservación, recomendación de menú o nos dará retroalimentación. La página envía una solicitud al microservicio correspondiente mediante el broker y estos generan una respuesta acorde. Para el administrador es muy similar, pero con una funcionalidad extra, la de cambiar el horario de reservación. 

![soad4 drawio](https://github.com/Heutlett/2024_SOAD_PROJECT_4/assets/44324449/abae12c9-b237-4ed0-a56c-dc1b0a8d7086)

# Mapeo de Servicios a Microservicios
El mapeo de los Servicios a Microservicios se realizó primeramente migrando las Cloud Functions y Pub/Sub del proyecto anterior al framework Flask de Python3. En el proceso de migración, se descompuso cada Servicio en Microservicios en base al criterio de responsabilidad única, es decir, cada Microservicio tiene unicamente un endpoint y se despliega individualmente permitiendo obtener las ventajas de escalabilidad independiente, despliegue independiente y resilencia (si un microservicio falla, los demás pueden seguir funcionando). A continuación, se muestra la descomposición de cada Servicio en Microservicios.

## Gestor de usuarios y autenticación
El Servicio Gestor de Usuario y Autenticación anteriormente tenía las responsabilidades de crear un usuario, cambiar la contraseña, verificar el usuario y obtener información del usuario a partir del JWT Token. Ahora estas responsabilidades se dividieron dando como resultado los siguientes microservicios:

* **[POST] crear_usuario:** Este microservicio se encarga de crear un nuevo usuario y añadirlo a la base de datos.
* **[GET] verificar_usuario:** Este microservicio se encarga de verificar si el token de el usuario es valido y no ha expirado, ademas extrae los datos del usuario del token.
* **[GET] obtener_usuario:** Este microservicio se encarga de generar el token del usuario a partir de sus credenciales.
* **[PUT] cambiar_contrasena:** Este microservicio se encarga de cambiar la contraseña del usuario y actualizarla en la base de datos.

## Gestor de menú y recomendaciones

## Gestor de reservaciones

## Chatbot de retroalimentación

# Despliegue mediante Minikube

![image](https://github.com/Heutlett/2024_SOAD_PROJECT_4/assets/44324449/fc2b8628-6c00-45f8-9e14-39b9a1e80e59)

# Broker

# Persistencia de datos


