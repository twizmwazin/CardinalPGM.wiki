Congratulations! You have now set up your server. Now what?

# Setting up Ranks and Flairs
If you have started up your server at least once, under `plugins/Cardinal` you will find `ranks.xml`.
Open up `ranks.xml` and start editing.

## `<rank>` tags

Currently, Cardinal supports five attributes.

| Attributes | Values                                                               | Usage                                             | Example                                      |
|------------|----------------------------------------------------------------------|---------------------------------------------------|----------------------------------------------|
| `name`     | Any string                                                           | Defines the name of the rank.                     | `<rank name="InternetFamous">`               |
| `staff`    | `true` or `false`                                                    | Sets if player is a staff member. Defaults to `false`.             | `<rank name="SeniorModerator" staff="true">` |
| `default`  | `true` or `false`                                                    | Sets if this is the default rank to be given. Defaults to `false`.      | `<rank name="Default" default="true">`       |
| `flair`    | Any string. The § symbol used for formatting is replaced with a `` ` `` (Grave Accent). | Gives the player a symbol/string before the name. Defaults to no flair.| ``<rank name="SeniorModerator" flair="`4❖">``  |
| `parent`   | Any `name` of a rank.                                                | Copies attributes of `parent` to current rank.  Defaults to no parents.   |                                              |


Example of using all five together:
``<rank name="Moderator" staff="true" flair="`c❖" parent="Default" Default="false">``



# Permissions

This is the list of all permissions that CardinalPGM has:

([Raw list](https://gist.github.com/Eudaldca/b8567ccb3bc91605da868695f06e3151))

|Permisson node|Notes|
|---|---|
|	cardinal.broadcast	|
|	cardinal.cancel	|
|	cardinal.chat.admin	| Controls both sending messages in /a and receiving them |
|	cardinal.chat.global	|
|	cardinal.chat.team	|
|	cardinal.match.cycle	|
|	cardinal.match.end	|
|	cardinal.match.setnext	|
|	cardinal.match.start	|
|	cardinal.modes.push	|
|	cardinal.newmaps	|
|	cardinal.poll.add	|
|	cardinal.poll.veto	|
|	cardinal.poll.vote	| Allows you to vote on polls without the -a flag |
|	cardinal.punish.ban	|
|	cardinal.punish.freeze	| You can /f players, but if you don't have the `cardinal.chat.admin` permission you won't see the freeze message|
|	cardinal.punish.kick	|
|	cardinal.punish.mute	| Controls both /mute and /unmute |
|	cardinal.punish.warn	|
|	cardinal.ranks.add	| Can manage all ranks |
|	cardinal.ranks.add.nameOfRank	| If you replace `nameOfRank` with the name of a rank, the permission will only affect that rank |
|	cardinal.ranks.remove	| Can manage all ranks |
|	cardinal.ranks.remove.nameOfRank	| If you replace `nameOfRank` with the name of a rank, the permission will only affect that rank |
|	cardinal.reload	|
|	cardinal.say	|
|	cardinal.team.alias	|
|	cardinal.team.force	|
|	cardinal.team.shuffle	|
|	cardinal.team.size	|
|	cardinal.teleport	| Observers have access to `/tp` regardless if they have this permission
|	cardinal.timelimit	| Controls changing the time limit
|	cardinal.update	|
|	cardinal.whitelist.add	|
|	cardinal.whitelist.all	|
|	cardinal.whitelist.bypass	| Not a command, you will always be able to join the server
|	cardinal.whitelist.clear	|
|	cardinal.whitelist.kick	|
|	cardinal.whitelist.list	|
|	cardinal.whitelist.off	|
|	cardinal.whitelist.on	|
|	cardinal.whitelist.reload	|
|	cardinal.whitelist.remove	|
|	cardinal.whitelist.status	|
|	cardinal.whitelist.team	|
|	cardinal.whitelist.toggle	|
|	cardinal.wildcard	| Players with this permission will be able to issue, for example, `/tphere *`
| minecraft.command.pardon | Don't forget to give this command to people who can ban
|	tnt.defuse	|