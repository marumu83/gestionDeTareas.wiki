La aplicación se desarrolla con una arquitectura de tres capas, a nivel de backend, se crea mediante Spring boot las capas de persistencia, servicios y presentación, para unir el backend con el front se hace uso de una api gateway dando así modularidad e independencia a los componentes, el front end es desarrollado en Nodejs y Html, a su vez la aplicación se divide en microservicios que son detallados a continuación. 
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

### Mysql

Microservicio que requiere de un servidor Mysql 5, crea una base de datos llamada tareasdb para la persistencia de los datos generados desde la aplicación.

###  Usuarios Service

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

# UsuariosServiceApplication
## UsuariosServiceApplication
### UsuariosServiceApplication





