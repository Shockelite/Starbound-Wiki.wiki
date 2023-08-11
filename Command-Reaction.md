### Description
Trigger scriptable proxy-sided actions when a player interacts with an object at location. This feature was abandoned and disabled due to lack of community interest.

> ⚠️ **Warning**  
> This command is obsolete, and was deprecated in previous builds.

***
### Aliases
`/action`

***
### Required Permissions
* Account: [[Assistant | Definitions#character-account-permissions]], [[Moderator | Definitions#character-account-permissions]], [[Administrator | Definitions#character-account-permissions]]
* Location: [[Trusted | Definitions#character-location-permissions]], [[Owner | Definitions#character-location-permissions]]

***
### Syntax
`/reaction [add|remove|clear] [coordinate] [action]`

***
### Examples
<details>
<summary>/reaction</summary> 

* List all reactions at this location.

</details>
<details>
<summary>/reaction clear</summary> 

* Removes all reactions for location.

</details>
<details>
<summary>/reaction add 200,200,4,4 kill</summary> 

* If a character interacted with an entity within x(200-204), and y(200-204): kill that character.

</details>
<details>
<summary>/reaction add 200,200,4,4 moveto:200,1200</summary> 

* If a character interacted with an entity within x(200-204), and y(200-204): teleport that character in the sky.

</details>


