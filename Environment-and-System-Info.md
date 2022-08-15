# System info

A lot of Tightener system info is accessible by way of `evalTQL`. Try running
```
evalTQL "sysInfo()"
```
and inspect the resulting JSON data structure.

`evalTQL` output can easily be captured into an environment variable. For example, to access the current Tightener version, you can use 

```
evalTQL "sysInfo().version"
```

Example command line script (Mac/Linux):
```
TIGHTENER_VERSION=`evalTQL "sysInfo().version"`
echo ${TIGHTENER_VERSION}
```

Example .bat script (Windows):
```
@ECHO OFF
FOR /f %%A IN ('evalTQL "sysInfo().version"') DO SET TIGHTENER_VERSION=%%A
ECHO %TIGHTENER_VERSION%
```

## Tightener Version

`sysInfo().version`

## Tightener Build Date

`sysInfo().buildDate`

## Tightener Build Time

`sysInfo().buildTime`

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