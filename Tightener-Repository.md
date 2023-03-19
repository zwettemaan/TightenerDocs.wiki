## Machine Hash table

hash_state, machine_register_hash, prv_machine_register_hash, last_accessed_date_hash

## Hashes in table:

### User

This is a GUID for a particular user or entity.

userGUID = hash(user name + email address + password).

The repo registers these userGUID. 

The validity of a userGUID can be verified by asking for the input data and re-generating the hash, then consulting the repo table for State = 1

### Machine

Each machine in the system has a machine_GUID, a randomly generated GUID. This GUID is retained locally, not stored in the repo.

The machine also stores a Last_Accessed_Date_Hash timestamp value which it received from the repo last time.

The machine can calculate a Local_Hardware_Hash = hash(user name, IP address, computer system info...)

machine_register_Hash = hash(machine_GUID + Local_Hardware_Hash)

The repo registers these machine_register_Hash. 
The repo can verify the validity of (machine_register_Hash, Last_Accessed_Date_Hash) by looking up machine_register_Hash, verifying the Last_Accessed_Date_Hash matches and verifying the Hash_State is 1.
