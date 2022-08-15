# Tightener Commands

Installing Tightener updates the PATH environment variable on your computer, and that gives you access to a set of Tightener-specific commands. 

You need to run a command line session in Terminal or the Windows Command Prompt (CMD) to use these commands.

The `cd_...` commands all have an underscore in the command name.

## cd_id

This command will consult your `config.ini` and then change directory into the designated InDesign application directory.

The relevant `config.ini` options are:
```
[placeholders]
INDESIGN_VERSION = 2022
INDESIGN_SDK_VERSION = 17.0
INDESIGN_COORDINATOR_SUFFIX = "${INDESIGN_DESKTOP_SUFFIX}"
INDESIGN_SERVER_CONFIGURATION = configuration
INDESIGN_SERVER_PORT = noport
```

## cd_samples

This command will change directory into the Tightener `SampleScripts` directory.

## cd_scripts

This command will change directory into the Tightener `CommandLine/Scripts` directory. Many of the commands documented here are in that directory. 

I made an effort to make all these scripts 'human-readable'. You're encouraged to open them in a text editor and inspect them to gain a better understanding of Tightener.

## cd_settings

This command will change directory into the local data directory used by Tightener. This is different for each platform.

- Mac: `~/Library/Application Support/net.tightener/`
- Windows: `%APPDATA%\net.tightener`
- Linux: `~/.net.tightener/net.tightener`

This directory contains the following subdirectories:

### Logs

This is a directory for keeping log files

### NamedPipes

On Mac and Linux, this directory contains the named pipes that allow coordinators to communicate with each other. Each named pipe is named after the coordinator that reads the pipe (e.g. the `main` coordinator will be reading a pipe by the name of `net.tightener.coordinator.main`.

On Windows, this directory contains a placeholder files that match the named pipes used for communication. Each placeholder file is named after the coordinator that reads the pipe (e.g. the `main` coordinator will be reading a pipe that corresponds to a placeholder file by the name of `net.tightener.coordinator.main`).

### SessionData

This directory contains temporary files which reflect the process ID of a running coordinator. It is used by the main coordinator to match a coordinator name with a running process.

### SysConfig

This directory stores the `config.ini` file for the computer.



