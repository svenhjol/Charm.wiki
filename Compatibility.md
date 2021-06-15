In Charm, features and mixins can cause conflicts with other mods.  Since the process of testing compatibility with other mods is slow, Charm has some functionality that allows you to blacklist specific Charm mixins.  You can read more about mixin blacklists on the wiki page.

## Mod list
The following is a list of mods that have been tested against Charm and any steps that must be taken to provide compatibility, such as disabling a specific Charm feature or blacklisting one or more mixins.  As more mods are tested or bug reports provided, this list will be updated.

#### Carpet
* Carpet 1.4.40+v210608, Charm 3.0.7, Fabric API 0.35.1
* No compatibility issues found

#### villagerfix
* villagerfix 2.0.3+1.17, Charm 3.0.8, Fabric API 0.35.1
* Charm's custom villagers won't offer trades due to Charm's trades not being serializable by villagerfix's JsonSerializer.  This will likely require a rework of all of Charm's trades and will be scheduled for a future version of Charm.