La aplicación se desarrolla con una arquitectura de tres capas, a nivel de backend, se crea mediante Spring boot las capas de persistencia, servicios y presentación, para unir el backend con el front se hace uso de una api gateway dando así modularidad e independencia a los componentes, el front end es desarrollado en Nodejs y HTML, a su vez la aplicación se divide en microservicios que son detallados a continuación. 
# 1º-Arquitectura

***

## +Microservicios

***

### -Node.js

* Componente: tareasNode
* Descripción: Se compone de todo el Front visible para el usuario y Middleware de conexión entre el Back de `Spring Boot` y el Front del propio `Node.js`.
* Dependencias:
  * `Axios v.1.6.8`
  * `Bcrypt v.5.1.1`
  * `Dotenv v.16.4.5`
  * `Express v.4.19.2`
  * `Pug v.3.0.2`


**Configuración de node_modules**

Como se puede ver en el enlace al archivo [node_modules](https://github.com/marumu83/gestionDeTareas/tree/developer/tareasNode/node_modules), solo aparece el archivo `.package-lock.json` con todas las dependencias del microservicio de `tareasNode`. Éste es el encargado de cuando se haga ```npm install``` coger todas esas dependencias e instalarlas en el proyecto.

**Configuración de public**

En esta carpeta [public](https://github.com/marumu83/gestionDeTareas/tree/developer/tareasNode/public) se localizan los [assets](https://github.com/marumu83/gestionDeTareas/tree/developer/tareasNode/public/assets/js) que se componen del archivo `script.js` que contiene los `eventListeners` del login y el registro para que cada vez que se pulse en un botón diferente se cambie de vista a la de login o a la de registro.

También contiene la carpeta [css](https://github.com/marumu83/gestionDeTareas/tree/developer/tareasNode/public/css) que tiene los dos archivos `css` usados para la página de registro y login y la de `CRUD de tareas`.

Aparte tiene también la página por defecto de error 404 en caso de que no se encuentre la ruta especificada en el buscador y la página de registro y login junto con los enlaces a los enrutadores de los endpoints del proyecto en ´Spring Boot´.

<img width="940" alt="register" src="https://github.com/marumu83/gestionDeTareas/assets/168754656/3fa45f51-55f7-482e-b846-90d6b072547b">

<img width="938" alt="login" src="https://github.com/marumu83/gestionDeTareas/assets/168754656/0b5ac4e5-2f06-4ffb-b383-a3a83e2700ad">

**Configuración de src**

Dentro de esta carpeta [src](https://github.com/marumu83/gestionDeTareas/tree/developer/tareasNode/src) se encuentran las [views](https://github.com/marumu83/gestionDeTareas/tree/developer/tareasNode/src/views) con todas las plantillas de `Pug` referidas a las tareas.

1. `(actualiza.pug)` Para el modificado de las tareas.

<img width="340" alt="modificación" src="https://github.com/marumu83/gestionDeTareas/assets/168754656/d9e8be13-ebbf-472c-9899-bf01c4376bd9">

2. `(lista.pug)` Para el listado y creación de las tareas.

<img width="940" alt="crear-tarea" src="https://github.com/marumu83/gestionDeTareas/assets/168754656/bc5c5ac1-a78f-42c8-9ffd-65422203eaec">

3. `(listausers.pug)` Para el listado de usuarios creados.

Dentro de esta carpeta también encontramos el archivo `app.js` que contiene todo el código referido a la conexión del `Axios`, el middleware y las relaciones con el back de `Spring Boot`.

Se compone de gets, put, delete y posts  que se forman de llamadas al `Axios` que comunican con `Spring Boot` a parte de la definición de los parámetros que se van a utilizar en los diferentes `endpoints`. Ya sea por Objetos con diferentes atributos específicos para cada `endpoint`.

Los métodos utilizados son:

* `/crear`
* `/lista`
* `/delete`
* `/modificar`
* `/update`
* `/registrousuario`
* `/listausuario`
* `/login`

**Configuración base del microservicio**

Se define en el `.gitignore` todos aquellos archivos que no vayan a subirse al repositorio de `GitHub` y en él se encuentra el `node_modules` para que cada vez que subamos una versión no se estén copiando y subiendo para que no ocupe espacio en el [Repositorio de GitHub](https://github.com/marumu83/gestionDeTareas) ya que son demasiados.

También se define un `Dockerfile` para poder dockerizar el microservicio y que el `docker-compose.yml` del proyecto pueda reconocerlo para lanzarlo en local más tarde.

Por último, en los `package-lock.json` se definen todas las dependencias que contiene el proyecto y en el `package.json` se define las dependencias usadas por el proyecto.


***

### -Api-Gateway

* Componente: api-gateway
* Descripción: es el encargado de redistribuir las peticiones directamente a los microservicios convenientes.
* Dependencias:
  * `Spring Cloud Starter Gateway`
  * `Spring Boot DevTools`
  * `Spring Boot Configuration Processor`
  * `Project Lombok`
  * `Spring Boot Starter Test`
  * `Spring Cloud Starter Netflix Eureka Client`


**Configuración de `application.properties`**

En este archivo radican todas las propiedades del microservicio. Se definen diferentes parámetros para que se puedan comunicar los diferentes componentes del proyecto en sí:
* Se configura el puerto por el que va a escuchar el `api-gateway` en este caso por el 8084.
* También se indica la URL por defecto por la que se va a conectar al microservicio de Eureka.
* Por último se definen los 3 enrutados hacia los microservicios de tareas, registro y autorización del login.

Ya habiéndole indicado a api-gateway los enrutados, una vez en ejecución los microservicios, en el momento que se haga una petición a un puerto en específico, el micro se encargará de enrutarlo directamente a tareas o usuarios y estos a su vez le referirán directamente al endpoint necesario.

**Configuración del resto del microservicio**

Se crea un archivo `Dockerfile` para el posterior procesado por el `docker-compose.yml`, pero para ello antes se hace `mvn clean` y `mvn install` para que se cree el archivo `api-gateway-0.0.1-SNAPSHOT.jar`, necesario para poder subir el micro a local.
No necesita nada más que configurar el `pom.xml` para que se reconozca como hijo del servicio padre que es el proyecto en sí.

***

### Mysql

Microservicio que requiere de un servidor Mysql 5, crea una base de datos llamada tareasdb para la persistencia de los datos generados desde la aplicación.

***

### Usuarios Service

* Componente: usuarios-service
* Descripción: Microservicio con doble propósito, la gestión del crud de usuarios y el login en la aplicación.
* Dependencias:

  * `Spring boot starter data jpa.`
  * `Spring cloud starter netflix eureka client`
  * `Spring boot starter web`
  * `Spring boot security core`
  * `Spring security config`
  * `Spring security web`
  * `Jakarta validation api`
  * `Jjwt api`
  * `Jjwt impl`
  * `Jjwt jackson`
  * `Spring boot configuration processor`
  * `Lombok`
  * `ModelMapper`
  * `H2 (base de datos en memoria para pruebas)`
  * `Spring boot devtools`
  * `Mysql conector j`


###     UsuariosServiceApplication

Clase main que se encarga de inicializar el microservicio.

###     Application.properties

Se encuentran las configuraciones necesarias para el correcto funcionamiento del microservicio, indica el puerto por el que escuchará las peticiones, los datos de configuración de la base de datos, la clave secreta para la generación de los jwt tokens y la url para el registro en el servidor eureka netflix.

##     Funcionamiento del microservicio

El microservicio de usuarios service permite las gestiones de guardado, leído, modificación y borrado de usuarios del sistema, además se encarga de la validación de datos para el logeado en la plataforma mediante la creación de un token jwt.


Componentes:
	
Modelo:

Perteneciente a la capa de persistencia, representa los datos necesarios para el registro de un nuevo usuario, mapeando los datos en la base de datos, validando que tanto el nombre de usuario como el email sean únicos, implementa la interfaz UsersDetail para el correcto manejo del mismo a la hora de hacer el login.
	
	Repositorio:

Repositorio de la clase usuario que implementa JpaRepository que proporciona métodos automáticos para diversas operaciones sobre la base de datos


	Servicios:

Consta de una interfaz que crea los métodos necesarios para la gestión de los usuarios y un servicio implementado que desarrolla dichos métodos y donde se aplica la lógica de negocio necesaria para el crud.

La capa de servicios tiene un mapeador automático que crea una instancia de la clase modelmapper convirtiendo el BO (Business Object) a objeto modelo y viceversa que serán utilizados a demanda en los métodos de usuarioservicioimpl

En la capa de servicios se encuentra también la clase AuthenticationService, recibe la request desde el controlador y se encarga de gestionar la autenticación y devolver el jwt token, que a su vez será generado desde la clase Jwtservice, previa generación

	Controller

Controlador que da respuesta a las peticiones http que se reciban, tanto para la gestión de usuarios como para el login del mismo recibiendo el usuario y contraseña y en caso de ser correctos devolviendo el token generado.

La capa controller maneja objetos DTO (Data Transfer Object), para el correcto mapeado entre DTO y BO se crean clases para el mapeo automatizado a demanda.

	Config

La clase JwtAuthenticationFilter se encarga de extraer el token de la cabecera de la petición y se establece el contexto de seguridad en base al usuario extraido.

Dentro del security BeansInjector  están los métodos AuthenticationManager del que se obtienen el proveedor de autenticación y el método AuthenticationProvider que lo proporciona.

HttpSecutiryConfig establece el nivel de seguridad para los entry point de la capa controlador.

Alberga también una clase que devuelve un objeto de la clase modelmapper para el mapeado automático de los distintos objetos de datos entre clases.

***

### Tareas Microservice

* Componente: tareas-service
* Descripción: Microservicio encargado de gestionar el crud de la entidad tareas
* Dependencias:

  * `Spring boot starter data jpa.`
  * `Spring cloud starter netflix eureka client`
  * `Spring boot starter web`
  * `Jakarta validation api`
  * `Spring boot configuration processor`
  * `Lombok`
  * `ModelMapper`
  * `H2 (base de datos en memoria para pruebas)`
  * `Spring boot devtools`
  * `Mysql conector j`

##     TareasServiceApplication

Clase main que se encarga de inicializar el microservicio.

##     Application.properties

Se encuentran las configuraciones necesarias para el correcto funcionamiento del microservicio, indica el puerto por el que escuchará las peticiones, los datos de configuración de la base de datos  y la url para el registro en el servidor eureka netflix


##     Funcionamiento del microservicio

El microservicio gestionará las peticiones para la creación, modificación, borrado y lectura de las tareas, recibiendo las peticiones desde los entrypoint en la capa de controlador y dando correcta respuesta a las mismas, se encuentra dividido en tres capas.

	Modelo

Perteneciente a la capa de persistencia, representa los datos necesarios para el guardado de una nueva tarea en la base de datos. 

	Repositorio

También en la capa de persistencia, implementa la interfaz JpaRepository proporcionando los métodos automáticos para las operaciones necesarias sobre la base de datos

	Servicios

Con un tareaservicio que define los métodos necesarios para la gestión de las operaciones de negocio en la capa de servicios, y una clase tareaserviciosimplque desarrolla dichos métodos aplicando toda la lógica necesaria.

La capa de servicios tiene un mapeador automático que crea una instancia de la clase modelmapper convirtiendo el BO (Business Object) a objeto modelo y viceversa que serán utilizados a demanda en los metodos de tareaserviciosimpl.

	Controller

Clase controlador que dará respuesta a las peticiones http recibidas en los entrypoint habilitados para la gestión de tareas tales como listado, creación, borrado y modificado.


La capa controller maneja objetos DTO (Data Transfer Object), para el correcto mapeado entre DTO y BO se crean clases para el mapeo automatizado a demanda.

	Config

Consta de una única clase que devuelve un objeto de la clase modelmapper para el mapeado automático de los distintos objetos de datos entre capas


###  Discovery service

* Componente: discovery-server
* Descripción:

Microservicio con el propósito de descubrimiento y registro de microservicios comprobando en tiempo real la disponibilidad de los mismos siendo estos los que se registran y envían periódicamente una señal de su estado.

## DiscoveryServerApplication

Clase main que se encarga de inicializar el microservicio, tiene la a anotación @EnableEurekaServer que indica que será el servidor donde se registrarán el resto de los microservicios

## Application.properties /  application.yml

Se encuentran las configuraciones necesarias para el correcto funcionamiento del microservicio, indica el puerto por el que escuchará las peticiones.

* Dependencias:
  * `Spring cloud starter netflix eureka server`
  * `Spring boot security core`
  * `Spring boot configuration processor`
  * `Lombok`
  * `Spring boot devtools`

<img width="932" alt="eureka" src="https://github.com/marumu83/gestionDeTareas/assets/168754656/afd47c63-3aff-4100-bc4e-82f2c1bde226">

### Despliegue en local

En la raiz de cada microservicio se encuentra un archivo dokerfile que tiene la configuración necesaria para crear una imagen y lanzarlo en un contenedor docker el archivo tiene la siguiente estructura:

`FROM openjdk:17-jdk-alpine` indica la imagen base que buscará en dockerhub para construir la imagen propia 
    
`COPY target/discovery-server-0.0.1-SNAPSHOT.jar discovery-server.jar` copia el .jar de la compilación en la raíz de la imagen.

`ENTRYPOINT ["java", "-jar", "discovery-server.jar"]` indica el punto de entrada, y lo que tiene que ser ejecutado cuando es montada la imagen.

desde la terminal, habiéndose ubicado en cada uno de los directorios raíz de cada microservicio, hay que ejecutar `docker build -t {nombre de la imagen} .` de esta manera se crean las imágenes en local, el siguiente paso es ejecutarlas desde un dockercompose.

## Docker-Compose

A continuación se detalla una parte del archivo docker-compose.yml que se encuentra en la raíz del proyecto


`version: '4'` Indica la versión de docker compose que va a utilizar,

`services:` indica donde empiezan a listarse las imágenes y contenedores que se van a ejecutar

  `discovery-server:` Nombre el servicio

   `container_name: discovery-server` nombre del contenedor

   `build: ./discovery-server` punto desde el que puede hacer el montaje de la imagen

   `image: discovery-server` imagen que tomará o construirá

   `ports: 
      - 8761:8761` mapeo de puertos

   ` depends_on:
      - ` indica que dicho servicio no puede ser lanzado hasta que el servicio que aparece en este campo, esté activo
    `networks: 
      - generics` red en la que interconectará los diferentes contenedores

`networks:
  generics:
    driver: bridge` definición del tipo de red y su nombre

Esta estructura se repite por cada uno de los servicios creados

## Ejecución de docker compose

Desde la terminal, habiéndose ubicado en la raíz del proyecto completo, se ejecuta: `docker compose up -d` desde ese momento dependiendo de la maquina en la que se ejecute, habrá que esperar un determinado tiempo para que todo esté activo.
![Captura](https://github.com/marumu83/gestionDeTareas/assets/158266728/fc5fe124-9f35-4e6c-b39f-3bc2b0b1aafd)


##  - Requisitos del Sistema

* Java: Se requiere Java 17 o superior.
* Maven: Se requiere Apache Maven 3.9.6 o superior para la compilación del proyecto.
* MySQL: Se necesita un servidor de base de datos MySQL para el almacenamiento de datos, pudiendo ser en local o en remoto según configuración.
* Navegador web: Se requiere navegador web para el acceso a la url del proyecto.
* Docker: la versión mas actual de docker desktop para poder ejecutar los contenedores de los servicios.