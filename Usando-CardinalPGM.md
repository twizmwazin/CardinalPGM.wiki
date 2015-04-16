# Usando CardinalPGM en un servidor

## Requisitos previos
¡Asegúrate de haber comprobado la guía de instalación si todavía estás atascado!

## Uso basico
Primero, carga la carpeta `maps/` con los mapas apropiados. Estos deben incluir una carpeta `region`, y los archivos `level.dat` y `map.xml`. La foto `map.png` es opcional, si quieres que la imagen del mapa aparezca como icono en la lista de servidores.

## Comandos
Todos los comandos se deben escribir en el siguiente formato:

|           Comando           |                                                      Uso                                                      |                      Ejemplo                      |
|:---------------------------:|:---------------------------------------------------------------------------------------------------------------:|:--------------------------------------------------:|
| `/help <topic> <page number>` | Para encontrar ayuda con comandos del servidor. `<topic>` : Tema específico `<page number>`: Número de página de ayuda | `/help Cardinal 2` : Muestra la página 2 de ayuda de Cardinal |

### Comandos básicos de configuración
|       Comando      |                                             Uso                                             |                     Ejemplo                     |
|:------------------:|:---------------------------------------------------------------------------------------------:|:-----------------------------------------------:|
| `/start <tiempo>`      | Empieza el mapa actual en `<tiempo>` segundos. Sin selección del campo `<tiempo>`, empieza en el tiempo por defecto (30 segundos) | `/start 15` : Empieza la partida en 15 segundos.            |
| `/cycle <-f> <tiempo>` | Rota al siguiente mapa en `<tiempo>` segundos. Sin seleccion del campo `<tiempo>` , rota en el tiempo por defecto (30 segundos)     | `/cycle 15` : Rota el mapa en 15 segundos            |
| `/setnext [mapa]`     | Establece en siguiente mapa. Requiere el campo [Mapa].                                                            | `/setnext Full Salvo` : Establece el mapa llamado `Full Salvo` |
| `/cancel`            | Cancela todas las cuentas atrás.                                                                       | `/cancel` : Para todas las cuentas atrás                   |
| `/recycle`           | Establece el siguiente mapa como el actual.                                                                 | `/recycle` : Establece el siguiente mapa como el actual.           |

### Comandos de moderación
|         Comando         |                                          Uso                                          |                                                      Ejemplo                                                     |
|:-----------------------:|:---------------------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------------------------------:|
| `/mod [jugador]`           | Hace al `jugador` moderador en el servidor. Falla si el jugador es operador en el servidor. | `/mod TiTo_418` : Hace a `TiTo_418` moderador en el servidor.                                                      |
| `/demod [jugador]`         | Elimina el rango moderador a `jugador`.                                                | `/demod CorruptMod` : Elimina el rango moderador a `CorruptMod`                                              |
| `/warn [jugador] [razon]` | Advierte a un jugador.                                                                         | `/warn XxSpammerxX No spammes el chat!` : Advierte a `XxSpammerxX`.                                                    |
| `/kick [jugador] [razon]` | Echa a un jugador del servidor.                                                         | `/kick iBlockGlicher Explotar bugs no esta permitido!` : Echa a `iBlockGlicher` y le muestra el mensaje. |
| `/ban [jugador] [razon]`  | Banea un jugador del servidor.                                                          | `/ban IAmAPlane No se puede volar aqui!` : Banea a `IAmAPlane` del servidor |
| `/timelimit <segundos>` | Establece un tiempo limite. | `/timelimit 100` : Establece el tiempo límite a 100 segundos. |
| `/team [force, alias, shuffle] [player, old team] [force team, new team]` | Manda a un jugador a un equipo determinado, renombra a un equipo, mezcla a los usuarios | `/team alias blue BestTeam`: equipo renombrado, |
### Comandos de jugadores

|        Comando       |                  Uso                  |                                                Ejemplo                                                |
|:--------------------:|:---------------------------------------:|:-----------------------------------------------------------------------------------------------------:|
| `/join <equipo>`       | Se une al equipo llamado  `equipo`.             | `/join Cyan` : Se une al equipo llamado `Cyan`                                                                |
| `/ready`             | Indica que el equipo esta preparado.                | `/ready` :  El equipo que puso el comando ahora está preparado para empezar                                        |
| `/class [Clase]` | Selecciona una clase                         | `/class Asesino` : Selecciona la clase llamada `Asesino`                                                            |
| `/classes`           | Lista de las clases disponibles en ese mapa | `/classes` : Lista de las clases.                                                                             |
| `/leave`             | Abandona el juego en curso                     | `/leave` : Hace que seas observador.                                                                       |
| `/t [mensaje]`       | Le dice a tu equipo `mensaje`.                   | `/t Nos atacan por izquierda!` : Le dice a tu equipo "Nos atacan por izquierda!"                                      |
| `/g [mensaje]`       | Le dice a todos `mensaje`                | `/g Bien jugado!` : Le dice a todos los equipos (Incluyendo observadores) "Bien jugado!"              |
| `/toggle [ajuste]`   | Cambia de ajuste.                       | `/toggle DeathMessages` : Cambia los mensajes de muerte en el chat de los jugadores. Esto no afecta a los demas. |
| `/settings`          | Muestra los ajustes disponibles             |                                                                                                       | `/settings` : Muestra los ajustes disponibles.