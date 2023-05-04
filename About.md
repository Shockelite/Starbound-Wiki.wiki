### Description
Get information about a character, account, and location.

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
* Rank
* Muted characters _`Self`_

**Location Information:**
* Warp coordinates _`Self(Not Visitor)`_
* Name
* Age _`Self`_
* Visits _`Self`_
* Owner _`Self`_
* Trusted accounts _`Self(Trusted, Owner)`_
* Allowed accounts _`Self(Trusted, Owner)`_
* Denied characters _`Self(Trusted, Owner)`_
* Current permission _`Self`_
* Current flags _`Self`_

***
### Syntax
`/about [character]`

***
### Examples
1. `/about` Get all information about your character.
2. `/about Mimic` Get information about another character with the name of "Mimic" if they are online.