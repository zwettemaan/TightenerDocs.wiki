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

All it stores are hashes/GUIDs, dates, and validity states. 

The repo can verify that a certain hash is present in the repository, what it's state value is, and when it was added to the repo, and when it was last accessed.

Hashes table: hash (guid string), state (int), last access date (date), date added (date)

state = 1: valid
state = 0: invalid

Public keys: the repo also contains public keys, keyed by a user hash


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

Once a GUID is associated with a certain computer or virtual machine it remains associated with that computer forever.

The reverse is not true: one particular computer will get more than one GUID associated with it as time passes.

Only one of those GUIDs is 'current' - all other GUIDs are invalid. 

They remain associated with the machine (so we know that the machine was tied to a particular GUID in the past), but are seens as 'previous GUID, now invalid'.

Tightener will assign a random GUID to a new computer or virtual machine and register this GUID into the Tightener repository.

localStateHash = hash(local situation data: user name, Ethernet card address, IP address, location data,...) 

The idea is that localStateHash is somewhat 'brittle' and changes if there is an indication the machine might not be the same machine any more (e.g. virtual clone: if the IP address changes, the GUID changes).

LOCAL:
  curGUID
  lastPingDate

REPO: 
   hash(curGUID + localStateHash), lastPingDate

If a computer already has a GUID, Tightener will occasionally verify this GUID: calculate the hash(curGUID + localStateHash) and ping the repo.

Things that might happen:

Computer changes, so localStateHash changes -> pinging the repo fails.

Computer is cloned -> two machines will have the same GUID. They might still retain the same localStateHash.

Computer A consults the repo and pings the curGUID with the lastPingDate. 

If curGUID is not registered, the repo tells computer A the GUID is invalid.

If the lastPingDate does not match, the repo invalidates the GUID (state = 0), and tells computer A the GUID is invalid.

If lastPingDate does match, the repo updates the lastPingDate and returns the info back to Computer A. Computer A registers the updated lastPingDate from the repo. The GUID is valid

If the GUID was invalid, a new GUID is created and registered with the repo. 

## Capability files

Signed JSON file, plain text. This file is human readable, but provable valid because it contains a signature that can be verified against the signer's public key.

----

## Features

### GUIDs and hashes

Tightener relies on a good hashing algorithm which can consume data and spits out an 128-bit hash. These hashes are treated like they are GUIDs. 

In the Tightener eco-system, when we talk about GUIDs we might either talk randomly generated GUIDs or calculated hashes in GUID format.

### Computer GUID

To work in the Tightener context, a computer needs a unique GUID.

This GUID must be unique, but not necessarily stable. 

Due to changes in internal or external circumstances, a computer might receive a different GUID.

As time goes, a computer will typically cycle through multiple GUIDs.

No two computers will ever be allowed to have the same GUID.

### Hardware GUID

Tightener can calculate a Hardware GUID for the computer it is running on.

The Hardware GUID is **not** used to identify computers. The only purpose of the Hardware GUID is to detect a possible configuration difference in the computer or its surroundings. 

The Hardware GUID does not need to be globally unique. 

This calculated GUID is a hash that combines a bunch of external factors: Ethernet MAC address, RAM size, computer name, operating system and version,... 

These external factors are chosen to be somewhat stable (i.e. changes occur in time spans of months, weeks or days).

In case we only were to select very few external factors to feed into the hash, there is a chance that two computers have the same Hardware GUID, and that is not a problem.

### Assigning Computer GUIDs

Each computer will be represented by two random GUID: a local GUID and a repo GUID.

- current local GUID
- current repo GUID
- timestamp of registration of the local GUID into repo

The repo GUID are permanent: once they are assigned to a computer, they remain associated even when the hardware GUID changes.

The local GUID are impermanent: each time a config change is detected because the hardware GUID changes, a new local GUID will be generated.

If a computer starts up without a local GUID, it is assigned a brand new local GUID.

Each time a computer's hardware GUID changes, it is be assigned a new local GUID.

When the computer gets a new local GUID, it will contact the Tightener repository, and send the following data:

- previous local GUID (can be empty) 
- timestamp of registration of the previous local GUID into repo    
- new local GUID    

The repository will look up the previous local GUID. 

If this previous local GUID can be found in the repo, the repo can determine the associated repo GUID of the computer.

If the previous local GUID cannot be found in the repo, then a new repo GUID is created by the repo and a new record is added to the database.

The repo now updates the local GUID in its tables, and sends a message to the computer containing the timestamp of registration and the repo GUID.

### Scenarios

1) A new computer

A new computer has no GUID yet, so the message it sends to the repo only contains the new local GUID.

The repo creates a new repo GUID for the computer and registers the local GUID and the repo timestamp.

The repo replies to the computer with the repo timestamp and the repo GUID.

The computer now knows it repo GUID, which is stable and will remain the same over time.

The computer stores the repo GUID and the timestamp for the next time round.

2) A computer where the hardware changes

The hardware GUID changes, and the computer sends a new local GUID to the server, along with the old local GUID and the repo timestamp.

The repo searches for a matching record. 

If no record can be found, a new record with a new repo GUID is created.

If the record can be found, the existing record is updated with the new local GUID, and the repo now knows the computer's repo GUID.

The repo replies to the computer with the repo timestamp and the repo GUID.

The computer verifies the repo GUID. 

If the repo GUID does not match, something is wrong, and we treat the computer as a new computer and start over.

If all is well, the computer stores the timestamp for the next time round.

3) A computer starts up and does a verification (e.g. once a day, once a week,...)

The hardware GUID has not changed. The computer sends its existing local GUID to the server along with the last repo timestamp.

The repo searches for a matching record (both local GUID and timestamp must match). 

If no record can be found, a new record with a new repo GUID is created.

If the record can be found, the existing record is updated with the current timestamp.

The repo replies to the computer with the repo timestamp and the repo GUID.

The computer verifies the repo GUID. 

If the repo GUID does not match, something is wrong, and we treat the computer as a new computer and start over.

If all is well, the computer stores the timestamp for the next time round.

3) A second, cloned computer starts up (e.g. a virtual machine clone, or a restored backup)

The hardware GUID has not changed. The computer sends its existing local GUID to the server along with the repo timestamp.

The repo searches for a matching record. No matching record can be found - the timestamp on the repo has been updated by the first cloned computer.  

A new record with a new repo GUID is created.

The repo replies to the computer with the repo timestamp and the repo GUID.

The computer stores the new repo GUID and the timestamp for the next time round.

## Allowance slots

The repo has a table with allowance slots. Each such slot is identified by a random GUID. 

There is a table that stores records with an allowance GUID and a repo GUID. These records associate a computer with an allowance.






