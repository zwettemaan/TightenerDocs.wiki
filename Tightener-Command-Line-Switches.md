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

## -w: quit delay in milliseconds

`-w` tells Tightener to wait for some time when it is instructed to quit (e.g. by a script that calls the `quit()` function).

Delaying the quit allows Tightener to continue receiving data and executing callbacks. This is useful when this Tightener coordinator is interacting with another coordinator, and the response might take a while to arrive. 

Example:

```
Tightener -N scriptrunner2 -w 10000
```

## -e: console echo type

(Internal).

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

`-e` determines how the internal console reading functions behave. This switch is only useful when debugging Tightener from the Xcode IDE: when doing that, the Tightener exhibits a 'double echo' and each typed character is echoed twice.

Setting `-e 0` turns off Tightener's own echo, leaving only the echo from Xcode, and that makes it possible to run Tightener in console mode from an Xcode IDE debug session.

