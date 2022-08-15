The Tightener executable, which drives commands like `rt`, `rrt`, `rre`, `evalTQL`... takes a number of command line parameters.

Some of these command line parameters have equivalent entries in the `config.ini`. 

When both `config.ini` and command line settings are used, the command line settings will take precedence over the values in the `config.ini`.


## -c: designated config.ini

`-c` instructs Tightener to use a different `config.ini` file, instead of the shared, system-wide `config.ini`

Examples:

```
Tightener -c ~/Desktop/myOwnConfig.ini
Tightener -c %USERPROFILE%\Desktop\myOwnConfig.ini
```

## -e: console echo type

(Internal).

`-e` determines how the internal console reading functions behave. This switch is only useful when debugging Tightener from the Xcode IDE: when doing that, the Tightener exhibits a 'double echo' and each typed character is echoed twice.

Setting `-e 0` turns off Tightener's own echo, leaving only the echo from Xcode, and that makes it possible to run Tightener in console mode from an Xcode IDE debug session.

Equivalent `config.ini` entry:

```
[config]
consoleEcho = 1
```

```
0 = NONE
1 = TERMIOS
2 = HARDCODED
3 = TERMIOS_AND_HARDCODED
```
Internally in C++
```
    if (fEchoType == EchoType::TERMIOS || fEchoType == EchoType::TERMIOS_AND_HARDCODED)
    {
        termios.c_lflag |= ECHO;
    }
    else
    {
        termios.c_lflag &= ~ECHO;
    }
...
                if (fEchoType == EchoType::HARDCODED || fEchoType == EchoType::TERMIOS_AND_HARDCODED)
                {
#if IS_MAC || IS_LINUX
                    putchar(c);
#endif // IS_MAC || IS_LINUX
#if IS_WINDOWS
                    if (c == '\r')
                    {
                        _putch('\n');
                    }
                    _putch(c);
#endif // IS_WINDOWS
                }
            }
```

## -i: interactive

The `-i` switch enables the Tightener console. It will allow direct keyboard input and will honor the backspace key.

The `console` coordinator is configured to use `-i`. 

`-s` and `-i` cannot be used at the same time.

Equivalent `config.ini` entry:

```
[config]
isInteractive = 1
```

Example:

```
Tightener -N myconsole -t n -i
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

## -r: remote coordinator

Send the script provided with the `-f` paramater to this coordinator.

The coordinator can be a fully qualified RDN (Reverse Domain Name) or a coordinator shorthand defined in the `config.ini` in the `[coordinatorMap]` section.

`-r` works together with `-f`.

Example:

```
Tightener -r indesign -f someScript.tql
```

## -s: make this coordinator long-lived

Most Tightener coordinators are short-lived, and try to quit ASAP (e.g. after running a script).

In some cases, we want to keep coordinators alive for a long time, as background processes.

This is achieved by using the `-s` switch.

Equivalent `config.ini` entry:

```
[config]
isServer = 1
```

`main` and `reflector` are two coordinators that are configured to be long-lived.

Example:

```
Tightener -N myOwnReflector -t n -s
```

## -w: quit delay in milliseconds

`-w` tells Tightener to wait for some time when it is instructed to quit.

Tightener might want to quit because it is a short-lived coordinator (non-server), or it is a long-lived coordinator (server) executing a script that calls the `quit()` function.

Delaying the quit allows Tightener to continue receiving data and executing callbacks. This is useful when this Tightener coordinator is interacting with another coordinator, and the response might take a while to arrive. 

Equivalent `config.ini` entry:

```
[config]
eventLoopMicroseconds = 50000
```

Example:

```
Tightener -N scriptrunner123 -w 10000
```
