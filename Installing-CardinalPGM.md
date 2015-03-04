##1. Prerequisites##
Before installing CardinalPGM, a Minecraft server running a recent build of [SportBukkit](https://github.com/OvercastNetwork/SportBukkit) is required. You can either build SportBukkit yourself from source or download it [here](https://repo.oc.tc/content/repositories/snapshots/tc/oc/sportbukkit/1.8-R0.1-SNAPSHOT/). You need the most recent sportbukkit-1.8.jar.

**Note:** SportBukkit is required as CardinalPGM uses API features not found in Bukkit or Spigot.

To build Cardinal, Maven, git(optional) and a working internet connection are required. An alternative to git is to just use the "clone on desktop" button available on the right hand side of the main project page, underneath the git clone address.

##2. Getting Cardinal##
As of time of writing this, no public releases of CardinalPGM are available. However, building CardinalPGM from source for testing purposes is recommended.
###Getting the Source###
CardinalPGM is hosted on GitHub, so Cardinal can be cloned via git. To clone Cardinal via Git, Windows users can install [this](http://git-scm.com/). Linux users can install Git from their standard repositories. To clone, in the terminal (GitBash on Windows) type `git clone https://github.com/twizmwazin/CardinalPGM.git`. The source will be located in a new folder called `CardinalPGM`.

Alternatively, you can download the project using the `clone with desktop` button underneath the git address on the main page. However, using this method you have to update the downloaded project every new version, while using git you can use `git pull https://github.com/twizmwazin/CardinalPGM.git` to update the project.


###Building with Maven###
CardinalPGM is a Maven project, so Maven 3.x is required to build CardinalPGM. An internet connection is also required to download the dependencies. Detailed information on installing Maven can be found [here](http://maven.apache.org/). Once Maven is installed, run `mvn clean install` in the project's root directory. CardinalPGM will be automatically built, the finished file will be found in `target/`, named `CardinalPGM-1.x-*.jar`. Do not use the version prefixed with `original`. Place the compiled jar in the `plugins/` folder of your SportBukkit server.

**Note:** Installing Maven on Windows may be found difficult by many users. If you are a Windows user, an alternative compilation method would be to install Maven in a Linux VM.

##3. Getting Maps and Configuring a Default Rotation##
Cardinal cannot function correctly without a `rotation.txt` and a maps repository, located in `maps/`. A useful resource for acquiring maps can be found [here](https://oc.tc/forums/topics/5394a1fd67d522c6ec004b15). The map will also require a `map.xml` file. XML files for all of Overcast's maps can be found at [maps.oc.tc](https://maps.oc.tc/) Once the map repository has at least one map, create a file named `rotation.txt` in the server's root directory. In the rotation file, add the name of the map. Each map in the rotation file should have it's own line.