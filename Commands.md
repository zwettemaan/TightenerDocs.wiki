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





