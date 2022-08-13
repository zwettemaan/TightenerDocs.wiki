# Cookbook

Getting familiar with Tightener.

Most of the action around Tightener is either 'behind the screens' or by way of the command line.

Once you have [installed](Installing) and [configured](Configuring) Tightener, we can start interacting with it.

## scriptrunner

We'll gradually explore our Tightener swarm. 

The first member of the swarm is called `scriptrunner`. This is a local Tightener instance whose sole purpose is to run TQL (Tightener Query Language) scripts from the command line.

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

## reflector

`net.tightener.coordinator.reflector` aka. `reflector` is a second type of coordinator. 

I use it mostly for testing - bouncing off stuff and making sure I see the correct echoes return.

First, type

```
killApps
whatIsRunning
```

This kills any Tightener nodes you might have running previously, then shows you what Tightener nodes are still running. There should not be any as we just killed them.

We'll now run the same `hello.tql` script but instead of using `scriptrunner` we'll send the script to the `reflector` and run it there.

```
cd_samples
rrt reflector hello.tql 1000
```

`rrt` is like `rt` but we also provide a target coordinator to use. 

We also add an optional `1000` which is 1000 ms or 1 second. 

Because `rrt` is also used with remote nodes, by default, `rrt` will wait for 10 seconds before terminating. 

In this example we don't need it to wait that long, hence the `1000`.

The result seems the same as with `rt`. But behind the screens a lot more has happened.

We've now started up a swarm with three nodes: `scriptrunner`, `main` and `reflector`.

We also triggered a chain of message transmissions:
```
scriptrunner -> main -> reflector -> main -> scriptrunner
```

When we run `rrt`, we launch `scriptrunnner` and instruct it to send the script `hello.tql` to a coordinator identified as `reflector`. 

`scriptrunner` will consult our `config.ini` to resolve the shorthand notation `reflector` into a full URL. 

This expands to `tgh://localhost/net.tightener.coordinator.reflector/default` which is the fully qualified URL for our `reflector`.

`scriptrunner` is not meant to communicate directly with `reflector` - it has to ask for help.

Any Tightener computer can run a swarm of Tightener nodes, and that swarm is set up as a star network. 

There can be many coordinators, plus a single `main` coordinator, in the center of the star.

The `main` coordinator is the only coordinator that is enabled to launch other coordinators, and can send messages to other coordinators on the same computer.

Any other coordinators can only launch the main coordinator (if it is not running yet). They can also send messages to `main`, which can then forward messages as needed. `main` is the hub for messaging.

1. So, `scriptrunner` starts, notices `main` is not running. It will launch `main`. 

2. Once `main` is up and running, `scriptrunner` sends `hello.tql` to main and tells it that this script needs to go to `reflector`.

3. `main` knows how to launch `reflector`. Once `reflector` is up and running, `main` sends the script to `reflector`

4. `reflector` runs the script which calls `stdOut()`. `stdOut()` will send output data back to the originator of the script (`scriptrunner`). `reflector` will send this data destined for `scriptrunner` to `main`.

5. `main` then forwards the data to `scriptrunner`.

6. Finally, `scriptrunner` displays the `stdOut()` info and quits.

Type

```
whatIsRunning
```

this will show you that there are two Tightener nodes still running in the background - `main` and `reflector`.

Running `killApps` will quit those.

## Need to use killApps after config.ini changes

The important thing to remember is that after you've made changes to `config.ini`, you should get into the habit of running `killApps`.

Otherwise, you might have coordinators running that have not 'seen' those changes.

But that is not all. `killApps` only quits 'pure' Tightener coordinators. 

It does not kill apps like InDesign who embed Tightener as a plugin.

If you are using InDesign or Xojo or any other tool that embeds Tightener as a plug-in, you need to quit and restart after `config.ini` has been changed.



