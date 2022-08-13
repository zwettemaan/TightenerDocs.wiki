# Cookbook

Getting familiar with Tightener.

Most of the action around Tightener is either 'behind the screens' or by way of the command line.

Once you have [installed](Installing) and [configured](Configuring) Tightener, we can start interacting with it.

We'll gradually explore our Tightener swarm. The first member of the swarm is called `scriptrunner`. This is a local Tightener instance whose sole purpose is to run TQL (Tightener Query Language) scripts from the command line.

## Hello world

Run the command (yes, with an underscore between `cd` and `samples`)
```
cd_samples
```

This will take you to the `SampleScripts` directory.

Run the command
```
rt hello.tql
```

This will launch Tightener with coordinator `net.tightener.coordinator.scriptrunner`, read and execute `hello.tql` and quit. The console should show
```
Hello from hello.tql
```

Use
```
cd_samples
editFile hello.tql
```

and 

```
cd_scripts
editFile rt
```

or

```
cd_scripts
editFile rt.bat
```

to view these files.





