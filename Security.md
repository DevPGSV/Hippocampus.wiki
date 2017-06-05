# SECURITY


## Protección frente a Inyección SQL

En el proyecto usamos la clase PDO para conectarnos con la base de datos. Esta capa de abstracción nos da más seguridad a la hora de evitar inyección sql, ya que en vez de concatenar strings para crear consultas, usamos placeholders que posteriomente asociamos con valores o variables.

## Seguridad de sesión de usuario

La contraseña de cada usuario guardada en la base de datos está hasheada 2 veces, con 2 salt distintos. La primera vez se hashea en el cliente con el primer salt. La segunda vez, se hashea en el servidor.

De esta forma, el navegador nunca envía la contraseña real, si no una ya hasheada. Esto permite protección frente a ataques MITM cuando la web no fnuciona con https.
