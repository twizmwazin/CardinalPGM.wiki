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

Allway the permissions is   <permission> <permission> </permission>