# Using CardinalPGM

## Pre-Requisites
Be sure to have checked out the installation guide if you are still stuck!

## Basic Usage
Load the `maps/` folder with proper maps first! Proper maps should include a `region` folder, a `level.dat` file, and a `map.xml` file. `map.png` is optional, if you want the map image to be displayed as the icon in the Multiplayer server list of the client.

## Commands
All commands will be given in this format:

|           Command           |                                                      Usage                                                      |                       Example                      |
|:---------------------------:|:---------------------------------------------------------------------------------------------------------------:|:--------------------------------------------------:|
| `/help <topic> <page number>` | To find help on commands used by the server. `<topic>` : Specifies topic `<page number>`:Specifies help page number | `/help Cardinal 2` : Displays Page 2 of Cardinal Help |

### Basic setup commands
|       Command      |                                             Usage                                             |                     Example                     |
|:------------------:|:---------------------------------------------------------------------------------------------:|:-----------------------------------------------:|
| `/start <time>`      | Starts current map in `<time>` seconds. Without `<time>` tag, starts in default time (30 seconds) | `/start 15` : Starts match in 15 seconds            |
| `/cycle <-f> <time>` | Cycles to next in `<time>` seconds. Without `<time>` tag, cycles in default time (30 seconds)     | `/cycle 15` : Cycles match in 15 seconds            |
| `/setnext [map]`     | Sets next map. Requires [Map] tag.                                                            | `/setnext Full Salvo` : Sets map named `Full Salvo` |
| `/cancel`            | Cancels all countdowns.                                                                       | `/cancel` : Stops all countdowns                    |
| `/recycle`           | Sets next map as current map.                                                                 | `/recycle` : Sets next map as current map           |

### Moderation Commands
|         Command         |                                          Usage                                          |                                                      Example                                                     |
|:-----------------------:|:---------------------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------------------------------:|
| `/mod [player]`           | Makes `player` a moderator on the server. Fails if player is an operator on the server. | `/mod SungMatt` : Makes `SungMatt` a moderator on the server.                                                      |
| `/demod [player]`         | Removes moderation powers from `player`.                                                | `/demod CorruptMod` : Removes moderator permissions from `CorruptMod`                                              |
| `/warn [player] [reason]` | Warns a player.                                                                         | `/warn XxSpammerxX Don't spam the chat!` : Warns `XxSpammerxX`.                                                    |
| `/kick [player] [reason]` | Kicks a player from the server.                                                         | `/kick iBlockSpammer Team Griefing is not allowed!` : Kicks `iBlockSpammer` and displays kick message accordingly. |
| `/ban [player] [reason]`  | Bans a player from the server.                                                          | `/ban IAmAPlane This is a no-fly zone!` : Bans `IAmAPlane` from the server |
| `/timelimit <add/set> <seconds>` | Adds/Sets time limit. | `/timelimit set 100` : Sets time limit to 100 seconds. |
| `/a [message]` | Sends a message to other administrators and moderators. | `/a Do I kick or ban this teamgriefer?` : Tells all other administrators and moderators "Do I kick or ban this teamgriefer?" |
### Player Commands

|        Command       |                  Usage                  |                                                Example                                                |
|:--------------------:|:---------------------------------------:|:-----------------------------------------------------------------------------------------------------:|
| `/join <team>`       | Joins a team named  `team`.             | `/join Cyan` : Joins team named `Cyan`                                                                |
| `/ready`             | Indicates team is ready.                | `/ready` :  Player that initiated command's team is now ready.                                        |
| `/class [className]` | Selects a class                         | `/class Sapper` : Joins class named `Sapper`                                                            |
| `/classes`           | Lists all classes available on that map | `/classes` : Lists classes.                                                                             |
| `/leave`             | Leaves current game                     | `/leave` : Makes you an observer.                                                                       |
| `/t [message]`       | Tells team `message`.                   | `/t The Reds are coming!` : Tells your team "The Reds are coming!"                                      |
| `/g [message]`       | Tells everyone `message`                | `/g Well played everyone!` : Tells all teams (Including observers) "Well played everyone!"              |
| `/toggle [setting]`   | Toggles settings.                       | `/toggle DeathMessages` : Toggles Death messages in chat for the player. Does not affect other players. |
| `/settings`          | Displays settings available             |                                                                                                       | `/settings` : Displays available settings.