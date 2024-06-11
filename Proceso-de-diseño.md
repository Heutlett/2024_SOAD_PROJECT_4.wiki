El proceso que se siguió para el diseño del sistema de restaurantes utilizando microservicios fue descomponer los servicios que tenían multiples responsabilidad en microservicios con responsabilidad única. A continuación se muestra el diagrama de contexto del sistema, luego se detalla la descomposición de cada servicio en los microservicios resultantes y el uso de Minikube como herramienta de despliegue local, posteriormente se explica el uso del broker para la simplificación de la comunicación entre el frontend y el backend y finalmente se detallará la decisión tomada para la persistencia de datos.

# Diagrama de contexto
El siguiente diagrama nos da una visión general del sistema y cómo interactúan sus partes. Para empezar, existen 2 usuarios distintos, un cliente y un administrador. El flujo del sistema para el cliente es el siguiente, el usuario ingresara a la página web del restaurante, y solicitara ya sea una reservación, recomendación de menú o nos dará retroalimentación. La página envía una solicitud al microservicio correspondiente mediante el broker y estos generan una respuesta acorde. Para el administrador es muy similar, pero con una funcionalidad extra, la de cambiar el horario de reservación. 

![soad4 drawio](https://github.com/Heutlett/2024_SOAD_PROJECT_4/assets/44324449/abae12c9-b237-4ed0-a56c-dc1b0a8d7086)

# Mapeo de Servicios a Microservicios

## Gestor de usuarios y autenticación

## Gestor de menú y recomendaciones

## Gestor de reservaciones

## Chatbot de retroalimentación

# Despliegue mediante Minikube

# Broker

# Persistencia de datos


