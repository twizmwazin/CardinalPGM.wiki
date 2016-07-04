#Actualización 1.9/1.10

**Nota**: Utiliza SportBukkit 1.10, es compatible con 1.9

##Que hay nuevo?

 - Se rehicieron todas las bossbars, ahora podes ver mas de una bossbar al mismo tiempo!
 - La carga de mapas ahora es recursiva, te permite tener sub-carpetas de mapas (Ej. maps/CTW,/DTM,/DTC,etc).
 - Se ha agregado un comando para recargar las configuraciones y los rangos (/cardinal -r).
 - Se ha agregado el comando /newmaps para recargar el repositorio de mapas.
 - Se han arreglado bugs con respecto a los atributos.
 - Nuevo sistema de kits más flexible y que permite kits como Fly, DoubleJump, Gamemodes, etc...
 - Se ha arreglado que los golpes de los observadores afecten a los mensajes de muerte.
 - Ahora puedes hablar en el chat si te quitan el op (era un bug en la 1.8).
 - Mejoras generales en el tabulador.
 - Se ha agregado la pantalla de reaparición.
 - Se han añadido los indicadores de daño flotantes (Encendidos por defecto, cambiar con `/toggle damage`)
 - Se ha añadido un indicador de velocidad de ataque en la action bar (Apagado por defecto, cambiar con `/toggle cps`)
 - Se ha puesto la velocidad de ataque x5
 - Las flechas no son afectadas por la velocidad del jugador y se ha mejorado la precisión de las mismas
 - Se han alargado las hitboxes de los jugadores para que midan 0.75 de ancho (+25% que por defecto)
 - **Se han añadido los Capture Points (KOTH)**
 - **Se han añadido Captura la bandera (CTF)**

**Nota**: Si quieres saber más acerca de estos cambios, por favor visita la [lista de commits](https://github.com/twizmwazin/CardinalPGM/commits/master)

**Nota**: Martin en los foros de overcast network ha hecho un sumario de todos los cambios en PGM(el plugin de Overcast Network) para la 1.9, que CardinalPGM también ha añadido [http://oc.tc/1.9](http://oc.tc/1.9) (En inglés)

##Como actualizar

 1. Apaga el servidor.
 2. Descarga la última versión de Cardinal [aquí](http://ci.twizmwaz.in/job/Cardinal/lastSuccessfulBuild/artifact/target/CardinalPGM-1.0-SNAPSHOT.jar).
 3. Reemplaza el viejo jar de Cardinal con el que acabas de descargar.
 4. Descarga la última versión de Sportbukkit 1.10 [aquí](https://build.oc.tc/job/SportBukkit/lastSuccessfulBuild/artifact/build/CraftBukkit/target/sportbukkit-1.10.2-R0.1-SNAPSHOT.jar) (baja al final de la pagina y descarga el ultimo .jar).
 5. Reemplaza el viejo jar de Sportbukkit con el que acabas de descargar, y renombralo a lo que sea que uses.
 6. En tu `bukkit.yml`, debajo de `settings:` agrega una nueva linea con `legacy-knockback: true` (Esto cambiara el knockback del server para que sea como en la 1.8)
 7. Debajo de `legacy-knockback: true`, agrega una nueva linea con `water-pushes-tnt: false` si no lo tienes todavía. [Ejemplo](http://pastebin.com/JT05tT00) (lineas 16 y 17)
 8. Enciende el servidor