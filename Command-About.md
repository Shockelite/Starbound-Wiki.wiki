### Description
Get information about a character, account, and location.

***
### Aliases
`/whoami`, `/serverwhoami`, `/whereami`, `/whereis`

***
### Syntax
`/about [character]`

***
### Examples
* `/about      ` - Get all information about your character.
* `/about Mimic` - Get information about another character with the name of "Mimic" if they are online.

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
* [Muted](./Mute) characters _`Self`_

**Location Information:**
* Warp coordinates _`Self(Not Visitor)`_
* Name
* Age _`Self`_
* Visits _`Self`_
* Owner _`Self`_
* [Trusted](./Trust) accounts _`Self(Trusted, Owner)`_
* [Allowed](./Allow) accounts _`Self(Trusted, Owner)`_
* [Denied](./Deny) characters _`Self(Trusted, Owner)`_
* Current permission _`Self`_
* Current flags _`Self`_