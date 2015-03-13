# Using CardinalPGM in a server

## Pre-Requisites
Be sure to have checked out the installation guide if you are still stuck!

## Basic Usage
Load the `/maps/` folder with proper maps first! Proper maps should include a `region` folder, a `level.dat` file, and a `map.xml` file. `map.png` is optional, if you want the map image to be displayed as the icon in the Multiplayer server list of the client.

## Commands
All commands will be given in this format:

|           Command           |                                                      Usage                                                      |                       Example                      |
|:---------------------------:|:---------------------------------------------------------------------------------------------------------------:|:--------------------------------------------------:|
| /help <topic> <page number> | To find help on commands used by the server. <topic> : Specifies topic <page number>:Specifies help page number | `/help Cardinal 2`  Displays Page 2 of Cardinal Help |

### Basic setup commands
|       Command      |                                             Usage                                             |                     Example                     |
|:------------------:|:---------------------------------------------------------------------------------------------:|:-----------------------------------------------:|
| /start <time>      | Starts current map in `<time>` seconds. Without `<time>` tag, starts in default time (30 seconds) | `/start 15` Starts match in 15 seconds            |
| /cycle <-f> <time> | Cycles to next in `<time>` seconds. Without `<time>` tag, cycles in default time (30 seconds)     | `/cycle 15` Cycles match in 15 seconds            |
| /setnext [map]     | Sets next map. Requires [Map] tag.                                                            | `/setnext Full Salvo` Sets map named `Full Salvo` |
| /cancel            | Cancels all countdowns.                                                                       | `/cancel` Stops all countdowns                    |
| /recycle           | Sets next map as current map.                                                                 | `/recycle` Sets next map as current map           |