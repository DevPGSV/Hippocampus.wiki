# Módulos

Los módulos son el fuerte de la aplicación. Son los que ofrecen los servicios para los usuarios.

Se colocan en la carpeta _modules_ situada en la raíz del proyecto.

Dentro de la carpeta _modules_ hay una carpeta por cada módulo, que contine todos los archivos que el módulo pueda necesitar.

Dentro de la carpeta del módulo debe existir un archivo llamado exactamente igual que la carpeta, terminado en _.php_. Este archivo debe contener una clase que se debe llamar igual que la carpeta del módulo, y que debe extender de *HC_Module*.

El constructor de la clase principal del módulo recibe una instancia del objeto **Hippocampus**, que deberá pasarle al constructor de la clase padre.

Un ejemplo de un módulo:

_modules/ExampleModule/ExampleModule.php_:

```php
<?php

class ExampleModule extends HC_Module {
  public function __construct($hc) {
    parent::__construct($hc);
  }
}
```
