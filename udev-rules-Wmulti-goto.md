# -Wmulti-goto

Warn when multiple `GOTO` specified in a same rule. This is not supported by
udev.

Problematic code:
```
GOTO="foo", GOTO="bar"
```
