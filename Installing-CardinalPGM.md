##1. Prerequisites##
Before installing CardinalPGM, a Minecraft server running a recent build of [SportBukkit](https://github.com/OvercastNetwork/SportBukkit) is required. You can either build SportBukkit yourself from source or download it [here](https://repo.oc.tc/content/repositories/snapshots/tc/oc/sportbukkit/1.8.7-R0.1-SNAPSHOT/). You need the most recent sportbukkit-1.8.7.jar.

**Note:** SportBukkit is required as CardinalPGM uses API features not found in Bukkit or Spigot.

To build Cardinal, Maven, git and a working internet connection are required. Do not use the `Download ZIP` button, as it marks versions as `unknown`.

##2. Getting Cardinal##
Cardinal can either be downloaded from the [public build server](http://ci.twizmwaz.in/job/Cardinal/lastSuccessfulBuild/) or built from source.
###Getting the Source###
CardinalPGM is hosted on GitHub, so Cardinal can be cloned via git. To clone Cardinal via Git, Windows users can install [this](http://git-scm.com/). Linux users can install Git from their standard repositories. To clone, in the terminal (GitBash on Windows) type `git clone https://github.com/twizmwazin/CardinalPGM.git`. The source will be located in a new folder called `CardinalPGM`.

###Building with Maven###
CardinalPGM is a Maven project, so Maven 3.x is required to build CardinalPGM. An internet connection is also required to download the dependencies. Detailed information on installing Maven can be found [here](http://maven.apache.org/). Once Maven is installed, run `mvn clean install` in the project's root directory. CardinalPGM will be automatically built, the finished file will be found in `target/`, named `CardinalPGM-1.x-*.jar`. Do not use the version prefixed with `original`. Place the compiled jar in the `plugins/` folder of your SportBukkit server.

**Note:** Installing Maven on Windows may be found difficult by many users. If you are a Windows user, an alternative compilation method would be to install Maven in a Linux VM.

##3. Getting Maps and Configuring a Default Rotation##
Cardinal cannot function correctly without a `rotation.txt` and a maps repository, located in `maps/`. A useful resource for acquiring maps can be found [here](https://oc.tc/forums/topics/5394a1fd67d522c6ec004b15) and [here](https://github.com/CoWinkKeyDinkInc/CardinalPGM-Maps). The map will also require a `map.xml` file. XML files for all of Overcast's maps can be found at [maps.oc.tc](https://maps.oc.tc/). Every time you add a new map, you should edit the `rotation.txt` file located in the root directory of your server and enter the name of your new map at the bottom of the list.

# Guide to set up a server
[Click me!](https://oc.tc/forums/topics/551fc76267d5221579001c44)