# 1º. Guía de instalación de la aplicación

## + Configuración en local

1. Abrir la terminal de Comandos. 
2. Escribir la siguiente sentencia `git clone https://github.com/marumu83/gestionDeTareas.git` y darle a Enter.
3. Esperar a que se descargue el repositorio de git y cuando se instale nos situamos en el repositorio con `cd .\gestionDeTareas`.
4. Escribir el siguiente comando en el terminal `mvn clean` y una vez finalice lanzamos el siguiente comando `mvn install`.
5. Por último iniciamos Docker Desktop (en caso de no tenerlo instalado [Docker](https://www.docker.com/products/docker-desktop/)). Una vez inicia Docker, su servicio ya esta activo por lo que nos dirigimos a la terminal y ponemos el último comando `docker-compose up`.


# 2º. Cómo usar la Aplicación

## Inicio desde 0

Para acceder a la Página Web, solo hace falta buscar en cualquier buscador `http://localhost:3000` y este nos llevará a la página de registro y login.

Una vez nos situamos en la página principal se nos presentarán dos opciones.

**1. Registrar a Usuario:** en este apartado se muestra un formulario con los campos de Nombre de Usuario, Email, Contraseña y Verificación de Contraseña. Sólo hace falta rellenar los campos como se debe y que las dos contraseñas coincidan.

**2. Loggear con Usuario:** en este apartados se muestra otro formulario pero este solo dispone de Nombre de Usuario y Contraseña. Sólo hace falta rellenar los campos con el usuario que se creó anteriormente y al hacerlo nos redirigirá a la página del CRUD Tareas.

## CRUD de Tareas

Simplificando el significado de **CRUD**, se atribuye a la creación, representación, modificación y eliminación de las tareas pertinentes.

**1. La creación de tareas:** se encarga del formulario superior de la página y dispone de un título de la tarea a crear, la fecha límite de la tarea y un comentario acerca de la tarea.

**2. El listado de las tareas:** una vez se crean las tareas y se le da al botón de enviar tarea, estas se muestran en una tabla en la parte inferior de la página. En la propia tabla, aparece tanto los campos del formulario como también la fecha de la última modificación, la fecha de la creación de la tarea y si esta se encuentra finalizada o no. Por defecto en cuanto se crea una tarea el campo de finalizada saldrá como false o como que no está finalizada.

**3. La modificación de tareas:** en la parte de la derecha de la tabla en cada una de las tareas que se crean, hay dos botones que se generan automáticos y que redirige el de modificación a una nueva pagina. En ésta se muestra un nuevo formulario para modificar los datos anteriormente introducidos de las tareas, pero aparte también hay un botón de marcar si se ha finalizado o no. Al introducir los nuevos datos en el formulario y darle al botón de Enviar tarea, la tarea elegida se modifica con los cambios establecidos y nos redirige a la página del CRUD de las tareas.

**4. La eliminación de tareas:** por último, el segundo botón que aparece en la tabla al lado de cada tarea creada es el botón de borrar, el cual dependiendo de la tarea a la que este asignado, la borrará.
