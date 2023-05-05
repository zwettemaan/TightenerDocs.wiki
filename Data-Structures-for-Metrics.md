## entityHandle

A single string that can contain some identifying data for a person or entity (company,...). 

This can be as simple as a short string, or as complex as a JSON file with an elaborate data structure containing data and meta-data.

## entityGUID

entityGUID = hash(entityHandle)

## entityPassword

A single string

## entityPrivateKey

Private entity key

## entityPublicKey

Public entity key

## capability
```
{
   receiver: {
       entityGUID: entityGUID,
       allowances: {...}
   }
   issuer: {
       entityGUID: entityGUID
       signature: signature of this capability data (minus signature)
   }   
}
```
## capabilityGUID

hash(capability)

## Tables
```
entities:
   entityGUID
   entityPublicKey
```

```
capabilities:
   capabilityGUID
   machineGUID
```

```
machines
   machineGUID
   localGUID
   timestamp
```
