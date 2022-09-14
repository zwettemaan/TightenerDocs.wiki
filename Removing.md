# Removing

The procedure below will not remove any Tightener plug-ins that you might have installed. 

You should remove these manually (e.g. from InDesign or Xojo)

## Mac

Right-click the `uninstall.command` script. The Mac might complain about unidentified developers. Click the _Open_ button.

Tightener will remove its settings to your `~/.zshenv` and `~/.profile` files.

Review these files to make sure you're OK with those changes.

## Linux

Start a Terminal window, navigate into the Tightener directory, and run the `uninstall.command` script.
```
./uninstall.command
```

Tightener will remove its settings to your `~/.bashrc` and `~/.profile` files.

Review these files to make sure you're OK with those changes.

## Windows

In Explorer, navigate to the Tightener directory and double-click the `uninstall.bat` script.

Tightener will revert the Windows user `PATH` and remove the Tighthener-specific environment variables from your user environment.

Two environment variables, `USER_PATH_SAVED_BY_TIGHTENER_UNINSTALLER` and `USER_PATH_SAVED_BY_TIGHTENER`, will remain. 

These are 'just in case' variables that have been saved by the installer and uninstaller.

If all is well, you don't need them and you can manually remove them.

Review these changes to make sure you're OK with them.

## Remove Directory

Now that all references to it have been severed, you can now remove the Tightener directory that you had downloaded
