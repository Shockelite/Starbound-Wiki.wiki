### Character Location Permissions
* `Explorer` - Location **not** [[claimed | Command-Claim]], and character **not** [[trusted | Command-Trust]] or the _Owner_.
* `Visitor ` - Location **is** [[claimed | Command-Claim]], and character **not** [[trusted | Command-Trust]] or the _Owner_.
* `Trusted ` - Location **is** [[claimed | Command-Claim]], and character **is** [[trusted | Command-Trust]] by _Owner_.
* `Owner   ` - Location **is** [[claimed | Command-Claim]], and character **is** the _Owner_.

These permissions are applied when you visit a location within Starbound. Your current permissions are visible in the [[about | Command-About]] command.

***

### Character Account Permissions
* `Guest        ` - Default.
* `Registered   ` - Authenticated with the [[login | Command-Login]] command.
* `Assistant    ` - Use [[teleport | Command-Teleport]] on other characters, access to audit logs.
* `Moderator    ` - Bypass [[mute | Command-Mute]], gains [[owner | Definitions#character-location-permissions]]-like permission on all locations but [[player ships | Definitions#location-types]]. 
* `Administrator` - Debug commands.

There are 5 account types in total that increase in overall permission. Your current permissions are visible in the [[about | Command-About]] command.

***

### Location Types
* `Player Ship     `
* `Celestial System`
* `Celestial World `
* `Instance World  `

Starbound has more built-in world types that are deemed _unimportant_.

***

### Character Context Permissions
* `Self        ` - If the targeted character is yourself.
* `Has Nickname` - If character currently has a nickname applied.