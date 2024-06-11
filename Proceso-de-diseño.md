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

El servicio Gestor de menú y recomendaciones tenía las responsabilidades de mostrar el menú del restaurante y realizar la recomendaciones de comidas en base a uno o dos platillos especificados por el usuario. Ahora estas responsabilidades se dividieron dando como resultado los siguientes microservicios:

* **[GET] obtener_menu:** Este microservicio se encarga de devolver el menu del restaurante al usuario.
* **[GET] obtener_recomendacion:** Este microservicio se encarga de devolver recomendaciones de comidas al usuario en base a una o dos comidas ingresadas por el usuario.

## Gestor de reservaciones
El servicio Gestor de Reservaciones tenía las responsabilidades de crear, editar, eliminar y obtener reservas, así como también mostrar el calendario de disponibilidad de mesas del restaurante. Ahora estas responsabilidades se dividieron dando como resultado los siguientes microservicios:

* **[POST] crear_reserva:** Este microservicio se encarga de crear una nueva reserva para un restaurante en específico.
* **[PUT] editar_reserva:** Este microservicio se encarga de editar una reserva existente en un restaurante en específico.
* **[DELETE] eliminar_reserva:** Este microservicio se encarga de eliminar una reserva existente en un restaurante en específico.
* **[GET] obtener_reserva_puntual:** Este microservicio se encarga de devolver la información de una reservación específica.
* **[GET] obtener_reservas_futuras:** Este microservicio se encarga de devolver las reservaciones futuras en base a una fecha.
* **[GET] obtener_reservas_pasadas:** Este microservicio se encarga de devolver las reservaciones pasadas en base a una fecha.
* **[GET] obtener_reservas_todas:** Este microservicio se encarga de devolver todas las reservaciones pasadas y futuras.
* **[GET] obtener_calendario:** Este microservicio se encarga de devolver al usuario el calendario con las reservaciones actuales del restaurante.

## Chatbot de retroalimentación
Esta funcionalidad ya era un microservicio anteriormente ya que solo tenía la responsabilidad de generar la retroalimentación por lo que no requirió un mapeo.

# Despliegue mediante Minikube
Para el despliegue de los microservicios se utilizó la herramienta Minikube la cual permite la capacidad de crear, probar y depurar microservicios en un entorno que simula un clúster de Kubernetes completo, pero localmente. Para cada microservicio se utilizó un pod de kubernetes, un pod es la unidad más pequeña y básica de despliegue en kubernetes, puede contener uno o más contenedores que comparten recursos y redes. Cada pod tiene un microservicio diferente y se acceden mediante la misma dirección ip pero con diferentes puertos. A continuación, se muestra una imagen donde se pueden observar los pods creados.

![image](https://github.com/Heutlett/2024_SOAD_PROJECT_4/assets/44324449/fc2b8628-6c00-45f8-9e14-39b9a1e80e59)

# Broker
El broker implementado juega un papel fundamental en el sistema de restaurantes para simplificar la comunicación entre el frontend y el backend. El broker de mensajes actúa como un intermediario que facilita el intercambio de mensajes entre los diferentes microservicios y el frontend de manera eficiente y desacoplada. La decisión del uso del broker en el sistema fue tomada para evitar que el frontend requiera utilizar diferentes urls para cada microservicio debido a que hay más de 15 microservicios y un cambio minímo en algún puerto o url simplemente se debe corregir en el broker y no en cada parte donde es llamado en el frontend. A continuación, se muestra una imagen de la evidencia del uso del broker desarrollado con Flask en Python3.

![image](https://github.com/Heutlett/2024_SOAD_PROJECT_4/assets/44324449/c5cd9739-c326-4563-82bc-4de8a9efc9dc)

# Persistencia de datos
Para la persistencia de datos en el sistema de restaurantes, se optó por utilizar una única base de datos para todos los microservicios. En un contexto más estricto de arquitectura de microservicios, lo ideal sería utilizar bases de datos separadas para cada microservicio, lo que permitiría una granularidad más fina y un aislamiento de datos más estricto. Sin embargo, tras un análisis exhaustivo de la complejidad del proyecto y las necesidades actuales, se concluyó que la implementación de múltiples bases de datos resultaría innecesariamente compleja.

## Recomendaciones para mejoras

### Bases de Datos Independientes por Restaurante
Implementar una base de datos separada para cada restaurante permitiría un aislamiento de datos más granular y una mejor personalización de las soluciones de almacenamiento según las necesidades específicas de cada restaurante.

### Base de Datos Separada para Gestión y Autenticación de Usuarios
Separar la gestión y autenticación de usuarios en una base de datos independiente podría mejorar la seguridad y la escalabilidad de los servicios de autenticación, permitiendo un manejo más eficiente de las operaciones críticas de seguridad y autenticación de usuarios.