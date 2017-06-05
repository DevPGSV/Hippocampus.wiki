# BASE DE DATOS


![Database structure](http://i.imgur.com/5AYvGD8.png)
[Ver imagen](http://i.imgur.com/5AYvGD8.png)

## Tabla `config`

Usada para guardar datos de configuración en forma de clave/valor.

Las claves se nombran con un sistema de namespaces por puntos, categorizando cada clave en categorías y subcategorías.

Las categorías usadas actualmente son:

 * site: configuración básica de la aplicación
 * db: información de la base de datos. En `db.version` guardamos la versión de la base de datos desde que iniciamos el proyecto.
 * module: información y configuración de los módulos.

La entrada `db.version` nos ha resultado muy útil durante la etapa de desarollo. Nos ha permitido trabajar todo el equipo con una misma base de datos, que podía ser exportada, incluida en el proyecto, y compartida a través del repositorio de git. Cuando el valor de `db.version` en la base de datos no coincidía con el presente en el código, el código actualizaba la base de datos usando el dump exportado previamente.

Para los módulos, siempre existen al menos 3 entradas por cada módulo (sustituyendo `[ModuleName]` por el nombre del módulo):

 * `module.[ModuleName].module`: contiene el nombre del módulo, que debería ser igual a `[ModuleName]`.
 * `module.[ModuleName].setup`: este valor se cambia a true una vez el módulo ha sido instalado correctamente, y se ha ejecutado la función `setup` del módulo (si la implementa). Si el módulo existe, pero el valor de este campo no es true, entonces se llama a la función setup del módulo para que realice su configuración inicial.
 * `module.[ModuleName].enable`: su valor se alterna entre true y false, según si el módulo está activado y desactivado.

Si un módulo necesita guardar valores en formato clave/valor, se recomienda seguir la siguiente convención:

`module.[ModuleName].[ConfigVariable]`

Siendo `[ConfigVariable]` la clave del valor a guardar, evitando `setup`, `module` y `enable`.

## Tabla `users`

## Tabla `users-1auth`

## Tabla `user-sessions`

## Tabla `roles`

## Tabla `watchdog`
