Tightener provides infrastructure that allows a developer to have control over how their software is used.

The Tightener infrastructure can be used to build trackers, licensing systems, activation systems, usage counters... 

Tightener itself is not directly handling any of these functions. 

It merely provides the necessary APIs and tools to implement such functions. 

Things like payments, activation codes,... are not handled by Tightener, and the developer remains in full control of their implementation.

## Tagging

Tightener will use GUIDs to tag all kinds of components of the system, and will track the relations between these components.

## Tightener Repository

To accomplish this, there is a centralized Tightener Repository on the internet.

In order to reduce the attack surface available to hackers, this repository does not contain any useful data. 

All it stores are hashes/GUIDs. All it can do is verify that a certain hash is present in the repository, or not.

### Example

An simplified example for clarification:

Instead of using a full name (e.g. 'Kris Coppieters') we calculate a salted, GUID-like hash. 

The salt value is itself a hash, derived from a secret user password, retained by the user, not communicated to the Tightener repository.

A hash cannot be reversed; it's a one-way mechanism. 
- Given the full name and user password we can immediately calculate the hash.
- Given the hash, it is computationally infeasible to recover the associated name or the password 

Because the hash is salted, even a dictionary lookup with a list of full user names does not work: a hacker would need a matching table of per-user salts in order to perform a dictionary lookup.

Individual computers and virtual machines get semi-permanent GUIDs assigned to them by Tightener. 

The Tightener repository registers the relation between the user and the computer by storing a hash of the concatenation (computer GUID + user name hash) in the repository.

That way, we can quickly verify that a particular user is associated with a particular computer, without ever storing the user's name or the computer GUID.

Such verification would be triggered from the computer in question, while the user is there to provide the password. 

That computer can calculate the hash value and then query the repository to see whether that hash exists in the repository.

We cannot scan or list out the table and get an overview of users and computers because the Tightener repository does not contain enough info to figure out any user names or computer GUIDs.

## Computer GUIDs

Once a GUID is associated with a certain computer or virtual machine it remains associated with that computer.

The reverse is not true: one particular computer can have more than one GUID associated with it.

However, only one of those GUIDs is 'current' - all other GUIDs are invalid. They remain associated (so we know that the computer has a particular GUID in the past), but only one of the GUIDs is valid.

Tightener will assign a random GUID to a new computer or virtual machine and register this GUID into the Tightener repository.

In the local storage of the computer, it will also store a creation hash. It will 

If a computer already has a GUID, Tightener will occasionally verify this GUID