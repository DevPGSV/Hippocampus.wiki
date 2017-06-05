# MÓDULOS > GESTIÓN ACADÉMICA

## Gestión de identidad

Este modulo permite al usuario visualizar todos sus datos que tenemos recogidos sobre él en nuestra base de datos, pero sin permitirle modificarlos. Algunos datos que aparecen por ahora son inventados y solo sirven para rellenar, ya que por ahora solo guardamos el nombre, el nombre de usuario y el email de cada usuario.   

## GEAportal

Este modulo permite al usuario acceder a su cuenta de GEAportal de la UCM en cualquier momento.
Funciona y se conecta usando un iframe.

Una vez activado el modulo , el usuario podrá acceder de manera sencilla a GEAportal introduciendo sus datos.  

## Campus Virtual

**Módulo sin implementar**

La idea inicial de este módulo era conectarse, a través de la API de Moodle, a la aplicación para poder listar los cursos en los que está suscrito un usuario y todo su contenido (apuntes, cuestionarios, calificaciones, entregas...)

Debido a la dificultad a la hora trabajar con la API, se intentó implementar el servicio a través de plugins externos (al igual que ocurre con el módulo Github) que permitieran la autenticación del usuario en un solo paso, pero debido a las restricciones de seguridad del campus virtual de la UCM, a la dificultad de implementación (y a no encontrarse entre los conocimientos adquiridos en la asignatura), se ha decidido no presentarlo.


## Biblioteca
Un módulo que permite poder acceder a tu cuenta de la biblioteca en cualquier momento.
Este módulo funciona y se conecta usando un iframe.

Puesto que se conecta de manera "sencilla", una vez habilitado por el administrador, el usuario
no deberá encargarse de ninguna modificación, solamente de introducir sus datos y conectarse.
