The Tightener executable, which drives commands like `rt`, `rrt`, `rre`, `evalTQL`... takes a number of command line parameters:

## -c: designated config.ini

`-c` instructs Tightener to use a different `config.ini` file, instead of the shared, system-wide `config.ini`

Examples:

```
Tightener -c ~/Desktop/myOwnConfig.ini
Tightener -c %USERPROFILE%\Desktop\myOwnConfig.ini
```

## -n: coordinator (Reverse Domain Name)

By default, when launching from the command line, Tightener will try to be `main` (aka `net.tightener.coordinator.main`)

`-n` tells Tightener what coordinator it should be. 

`-n` expects a full Reverse Domain Name

Also see `-N`

Examples:

```
Tightener -n net.tightener.coordinator.console
Tightener -n net.tightener.coordinator.my_own_coordinator
```

When picking your own coordinator name, you can add the necessary sections to the `config.ini` to determine how this coordinator should work .

For example, I use this to create multiple `reflector` coordinators, and test scripts that bounce messages between them.

## -N: coordinator (short name)

`-N` is almost the same as `-n`. Tightener will prefix the name given with `-N` with `net.tightener.coordinator.`.

These two command lines are equivalent:

```
Tightener -N console
Tightener -n net.tightener.coordinator.console
```


