### Description
Enable whitelist mode or disable to use blacklist mode. This will not trigger automatic kicks if someone is already at location, use command [[/kick | Command-Kick]] in that case.

> ℹ️ **Info**  
> This command is not available in vanilla Starbound servers.

***
### Required Permissions
* Account: [[Registered | Definitions#character-account-permissions]]
* Location: [[Trusted | Definitions#character-location-permissions]], [[Owner | Definitions#character-location-permissions]]

***
### Syntax
`/whitelist [true|false]`

***
### Examples
<details>
<summary>/whitelist</summary> 

* Toggle this setting.

</details>
<details>
<summary>/whitelist true</summary> 

* Enable whitelist mode and disable blacklist.
* Whitelist mode prevents everyone from joining except for accounts added to the [[/allow | Command-Allow]] list.

</details>
<details>
<summary>/whitelist false</summary> 

* This is the default option for all locations.
* Enable blacklist mode and disable whitelist.
* Blacklist mode allows everyone from joining except for characters added to the [[/deny | Command-Deny]] list.

</details>


