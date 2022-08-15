# Environment Variables

## alias

On Mac and Linux, some of the commands provided by Tightener are implemented as aliases, rather than scripts.

For example, Windows has `cd_id.bat`; Mac and Linux have an alias `cd_id`.

These aliases include:

```
cd_id
cd_settings
cd_tightener
cd_samples
cd_scripts
```

To see these aliases:

```
cd_scripts
editFile setPathMac
```

or

```
cd_scripts
editFile setPathLinux
```

## TIGHTENER_BINARIES

`TIGHTENER_BINARIES` is a path to where the binary executables for the installed Tightener are installed.

## TIGHTENER_RELEASE_ROOT

`TIGHTENER_RELEASE_ROOT` is the base path of the installed Tightener.

## TIGHTENER_SCRIPTS

`TIGHTENER_SCRIPTS` is the path to where the command line scripts for the installed Tightener are.

## PATH

The `PATH` on a computer with Tightener will include the `TIGHTENER_BINARIES` and `TIGHTENER_SCRIPTS` directories.