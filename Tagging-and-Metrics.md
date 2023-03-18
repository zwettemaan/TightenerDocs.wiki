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

All it stores are hashes/GUIDs. All it can verify is that a certain hash is in the repository, or not.

An simplified example for clarification:

Instead of using a full name (e.g. 'Kris Coppieters') we use salted, GUID-like hashes. The salt value is derived from a user password, retained by the user, not communicated to the Tightener repository.

The hash cannot be reversed; it's a one-way mechanism. 
- Given the full name we can immediately calculate the hash.
- Given the hash, it is computationally infeasible to recover the associated name. 

Because the hash is salted, even a dictionary lookup of full names does not work: a hacker would need a matching table of individual salts in order to perform a dictionary lookup.

Individual computers and virtual machines get semi-permanent GUIDs assigned to them by Tightener. 

The Tightener repository registers the relation between the user and the computer by storing a hash of the concatenation (computer GUID + salted user name hash) in the repository.

That way, we can quickly verify that a particular user is associated with a particular computer, without ever storing the user's name or the computer GUID: such verification would run from the computer, while the user is there to provide the password, so that computer can calculate the hash value, then query the repository to see whether that hash exists in the repository.

We cannot scan or list out the table and get an overview of users and computers because the Tightener repository does not contain enough info to figure out any user names or computer GUIDs.

## Computer GUIDs

Once a GUID is associated with a certain computer or virtual machine it remains associated with that computer.

The reverse is not true: one particular computer can have more than one GUID associated with it.

However, only one of those GUIDs is 'current' - all other GUIDs are invalid. They remain associated (so we know that the computer has a particular GUID in the past), but only one of the GUIDs is valid.

