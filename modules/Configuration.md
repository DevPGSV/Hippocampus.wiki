# MÓDULOS > CONFIGURACIÓN

El contenido de estos módulos solo es accesible a usuarios administradores.


## reCaptcha

Gracias a este módulo el administrador de la página puede añadir facilmente un captcha en la página de registro para evitar registros automatizados con bots.
Este módulo es muy fácil de usar. Tras instalarlo y activarlo aparecerá un nuevo icono en el menú lateral. Arrastrando este icono a una de las ventanas de la vista se podrá configurar. Siguiendo las instrucciones se obtienen 2 códigos (una clave publica y una secreta) que se introducen en los campos de texto.
Mientras el módulo esté activo y configurado, en la página de registro aparecerá un captcha que deberá ser completado correctamente para procesar el registro.

Este módulo registra un _api callback_ con la id `register`, lo que implica que capturará y procesará el envío del formulario de registro. El código que procesa la petición es similar, añadiendo simplemente la comprobación del captcha.


## ModuleManager

Este módulo está activo por defecto. No se puede desactivar.
Los administradores pueden usar este módulo para activar o desactivar los módulos presentes en la aplicación.

Los módulos desactivados no crearán entradas en el menú lateral, ni podrán capturar llamadas a la api, ni mostrar contenido en las ventanas de la vista de usuario. Un módulo desactivado será completamente ignorado por la aplicación.

Tras activar un módulo, el admnistrador que lo active tendrá que actualizar la página para ver los cambios, ya que cuando se cargó la página anteriormente el módulo no estaba activo.


## ThemeManager

Los administradores usarán este módulo para activar el tema.

Solo puede haber un tema activado, por lo que si se intenta desmarcar un tema, no dejará. Además, cuando se active un tema se desactivarán el resto automáticamente.Por defecto está activo el tema Default.

Tras activar el tema, el admnistrador que lo active tendrá que actualizar la página para ver los cambios, ya que cuando se cargó la página anteriormente el tema activo era el anterior.

