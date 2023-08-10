### Description
Retrieves various server-side information about characters. This combines several conventional commands.

> ℹ️ **Info**  
> This command is not available in vanilla Starbound servers.

***
### Aliases
`/whoami`, `/serverwhoami`, `/whereami`, `/whereis`

***
### Syntax
`/about [character(name|id)]`

***
### Examples
<details>
<summary>/about</summary> 

* Get information about your character, account, and location.

</details>
<details>
<summary>/about Mimic</summary> 

* Get information about the connected player with the character name Mimic.

</details>

***
### Result
**Character Information:**
* Full name
  * This includes colors codes (`^` is replaced by `*`)
* Full nickname
  * This includes colors codes (`^` is replaced by `*`)
* Species
* Age _`Self`_
* Asset hash _`Self`_
* Ship size _`Self`_

If a player is signed-in, some account information will show.

**Account Information:**
* Username
* Current rank
* [[Muted | Command-Mute]] characters _`Self`_

**Location Information:**
* Warp coordinates _`Self(Explorer, Trusted, Owner)`_
* Name
* Age _`Self`_
* Visits _`Self`_
* Owner _`Self`_
* [[Trusted | Command-Trust]] accounts _`Self(Trusted, Owner)`_
* [[Allowed | Command-Allow]] accounts _`Self(Trusted, Owner)`_
* [[Denied | Command-Deny]] characters _`Self(Trusted, Owner)`_
* Current permission _`Self`_
* Current flags _`Self`_