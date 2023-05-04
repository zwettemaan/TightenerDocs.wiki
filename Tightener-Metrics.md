## GUIDs and hashes

Tightener relies on a good hashing algorithm which can consume data and spits out an 128-bit hash. These hashes are treated like they are GUIDs. 

In the Tightener eco-system, when we talk about GUIDs we might either talk randomly generated GUIDs or calculated hashes in GUID format.

Terminology:

- machine GUID
- local GUID
- hardware GUID
- allowance GUID

## Tightener repository

There is a central Tightener server which serves as a repository for GUIDs.

The server contains very little data. All it stores are GUIDs and relations between GUIDs.

No personal information is stored: no names, passwords, allowances, licenses...

The Tightener repository contains the following tables:

machines:
  machineGUID
  localGUID
  timestamp

allowances:
  allowance GUID
  machine GUID

## Machine GUID

To work in the Tightener context, a computer needs a stable, globally unique GUID. 

This will be called a 'machine GUID'.

The machine GUID must be unique, and will be fairly stable. 

A machine GUID can be forcibly change due to special circumstances.

For example, cloning a virtual computer, or restoring an older image backup onto replacement hardware. 

Any 'alter ego' will be assigned a new machine GUID.

## Hardware GUID

Tightener can calculate a hardware GUID for the computer it is running on.

The only purpose of the hardware GUID is to detect a possible configuration difference in the computer or its surroundings. 

The hardware GUID is **not** used to identify computers and the hardware GUID does not need to be globally unique. 

This calculated GUID is a hash which combines a bunch of external factors: things like Ethernet MAC address, RAM size, computer name, operating system and version,... 

These external factors will be chosen to be somewhat stable. Changes should occur occasionally, over time spans of months, weeks or days. A calculated hardware GUID will remain the same for some period of time.

No issues occur even if there is a non-negligible chance that two computers have the same hardware GUID.

## Assigning Machine GUIDs

Each computer will be represented by two randomly generated GUID: a local GUID and a machine GUID.

Machine GUID are permanent in normal circumstances. Once assigned to a computer, they remain associated with that computer even when the hardware GUID or local GUID changes. 

In some edge cases, a machine might be forced to give up its hardware GUID and can be assigned a new one.

Local GUID are impermanent. Each time a config change gets detected through a hardware GUID change, a new local GUID will be generated.

When a computer starts using Tightener, it initializes the following variables from a preferences file:

- `previousLocalGUID` 
- `previousRepoTimestamp`
- `previousHardwareGUID`

The following scenarios can play out:
```
hardwareGUID = CalculateHardwareGUID()
if (! previousLocalGUID) {
    localGUID = NewRandomGUID()
} 
else if (hardwareGUID != previousHardwareGUID) {
    localGUID = NewRandomGUID()
} 
else {
     localGUID = previousLocalGUID
}
```

Then the computer will send a message to the Tightener repository with the following data:
```
(previousLocalGUID, previousRepoTimestamp, localGUID)
```

The repository will perform a look up in the machines table.
```
machineRecord = findMachine(localGUID);

if (machineRecord)
    if (machineRecord.timestamp != previousRepoTimestamp) {
        machineRecord = undefined
    }
}

newRepoTimestamp = now()

if (! machineRecord) {

    machineGUID = NewRandomGUID()
    appendMachine(
    { 
        localGUID: localGUID,
        timestamp: newRepoTimestamp,
        machineGUID: machineGUID
    })

else {
    machineGUID = machineRecord.machineGUID
    updateMachine(localGUID,
        { 
            timestamp: newRepoTimestamp,
        })
    )
}
sendReply({
    timestamp: newRepoTimestamp,
    machineGUID: machineGUID
})

```

The computer receives these and saves the data provided to the preferences file:

- `localGUID` 
- `newRepoTimestamp`
- `hardwareGUID`

## Allowance slots

The repo has a table with allowance slots. Each such slot is identified by a random allowance GUID. 

Allowances can represent all kinds of things - a license to run software, an ownership certificate,...

If someone wants to allow a second party some favour or feature, they will encode this into a JSON file. 

The details of the JSON file are not determined by Tightener. 

In this JSON file, they will then also store an allowance GUID, and then 'seal' the JSON file by hashing and electronically signing it. 

This allowance file can then be handed to the second party. Tightener can verify that this file is genuine by checking the hash and the signature. 

When the software needs to verify that something is allowed, it will read the JSON file, extract the allowance GUID as well as the machine GUID and check with the repo whether these two GUIDs are linked.
