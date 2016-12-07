##Easy installation
This is an easy instalation guide, updated to the latest changes in Cardinal, since we have repositories now and defauts are not a need anymore, this guide will get your server running in no time. After installing, you may want to consider reading the second part where we talk about how to add maps.

## Step-to-step install/update guide
 1. Stop the server (if it's running)
 2. Download the latest version of Sportbukkit 1.11 [here](https://build.oc.tc/job/SportBukkit/lastSuccessfulBuild/artifact/build/CraftBukkit/target/sportbukkit-1.11-R0.1-SNAPSHOT.jar).
 3. Download the latest version of Cardinal [here](http://ci.twizmwaz.in/job/Cardinal/lastSuccessfulBuild/artifact/target/CardinalPGM-1.0-SNAPSHOT.jar).
 4. In the server folder, place your Sportbukkit jar (the one you just downloaded).
 5. In the plugin folder, place your Cardinal jar (the one you just downloaded)
 6. In the server's `bukkit.yml`, below `settings:` add a new line with `legacy-knockback: true`, and a new line with `water-pushes-tnt: false` if it isn't already present. [Example, look at lines 16 & 17](http://pastebin.com/JT05tT00)
 8. Start the server.

## Maps & Repositories
So after this, you will be running a server, with no maps, a default map has been built inside the jar, so the server will still be able to boot even without maps.
Maps are managed in repositories, each repository contains a list of maps (run [`/repos`](https://i.imgur.com/sUYHtuP.png) to see a list of repos), by default, you will have the "DefaultRepository"(this one you can't tamper with) and the "maps" repository, that will load all the maps inside the `maps` folder located on your server folder.

So repositories, are defined in your config file, let's use this example:
```
repos:
- maps
- git:https://github.com/Pablete1234/PPTM
- git:https://user:password@someServer.com/Some/Path/HiddenRepo
```
This server would load 4 repositories ([`/repos example with 3 repos`](https://i.imgur.com/sUYHtuP.png)):
 1. DefaultRepository, provides fallback/default map.
 2. FileRepository (maps), loads all maps inside the `maps` folder.
 3. GitRepository (PPTM), will load all the maps in the public PPTM git repo hosted on `github.com`.
 4. GitRepository (HiddenRepo), will load all maps in the private repo, connecting as `user:password` hosted in `someServer.com`

Both local repositories and remote password-protected repositories will remain hidden to non-op players for security reasons, knowing the remote system path for the repo doesn't seem like a good idea and password protected repositories make sense they get hidden.

Players with op will be able to see the path for the repository, but for obvious reasons user and password won't be shown.

All repos can be reloaded with `/newmaps`, but make sure you run `/cardinal -r` to reload the config first if that's what you edited (added/removed repos).

So, what's good about remote repositories? You don't need to handle them, they are managed by someone who dedicates his time to keeping the maps up to date, and you just need your server to restart or run `/newmaps` to get all of the maps updated from the repository.

## Map commands
The introduction of multiple repositories, will end up creating duplicate maps, you may have lots of repos and guaranteeing each map is only loaded once between all the repos is most likely not ever going to happen. So, how do we use maps that have the same name? by their id.

Loaded maps will be assigned an id when they are added to the server (beware, this id is by no mean permanent and may change on server restart or when running `/newmaps`), all commands that display a map have a -l (long) argument (ex: [`/next -l`](https://i.imgur.com/1O8ZgeA.png), [`maps -l [page]`](https://i.imgur.com/z20VFge.png), [`map -l [mapName]`](https://i.imgur.com/Voo6FOJ.png)) and all the commands that use a map as argument, now have a -m (map) argument (ex: `/setnext -m 30`, `/cycle 10 -m 30`, [`/map -lm 30`](https://i.imgur.com/IgCKjbd.png)), and if you try to use an ambiguous map name ([`/map go`](https://i.imgur.com/3nyqvGd.png)) it will print a list of maps and their id's, so you can easily replace the map name in your command with their id if it turns out to be a problem.

Another thing to keep in mind is `/map -l` will show the repository the map comes from, so you can also use that to pick between two maps (run `/map [name]`, run `/map -lm [id]` with all the maps that matched the name, and see what one is the one that comes from the repository you want).
