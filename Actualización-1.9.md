#Actualización 1.9

##Que hay nuevo?

 - Se rehicieron todas las bossbar, ahora podes ver mas de una bossbar al mismo tiempo!
 - La carga de mapas ahora es recursiva, te permite tener sub-carpetas de mapas (Ej. maps/CTW,/DTM,/DTC,etc).
 - Se ha agregado un comando para recargar las configuraciones y los rangos (/cardinal -r).
 - Se ha agregado el comando /newmaps para recargar el repositorio de mapas.
 - Se han arreglado bugs con respecto a los atributos.
 - Nuevo sistema de kits más flexible y que permite kits como Fly, DoubleJump, Gamemodes, etc...
 - Se ha arreglado que los golpes de los observadores afecten a los mensajes de muerte.
 - Ahora puedes hablar en el chat si te quitan el op (era un bug en la 1.8).

##Como actualizar

 1. Apaga el servidor.
 2. Descarga la última versión de Cardinal [aquí](http://ci.twizmwaz.in/job/Cardinal/lastSuccessfulBuild/).
 3. Reemplaza el viejo jar de Cardinal con el que acabas de descargar.
 4. Descarga la última versión de Sportbukkit [aquí](https://repo.oc.tc/content/repositories/snapshots/tc/oc/sportbukkit/1.9.2-R0.1-SNAPSHOT/).
 5. Reemplaza el viejo jar de Sportbukkit con el que acabas de descargar, y renombralo a lo que sea que uses.
 6. Si tienes algún valor importante en tu config.yml que desees mantener (Por ejemplo, el server-message), guárdalo en otro lugar.
 7. Borra tu config.yml en /plugins/Cardinal.
 8. Enciende el servidor, se generará un nuevo archivo de configuración.
 9. Copia los valores antiguos al nuevo archivo y ejecuta `/cardinal -r` (Ejecuta `/recycle` para aplicar todos los cambios).