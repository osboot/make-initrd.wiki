# -Wmulti-label

Warn when multiple `LABEL` specified in a same rule. This is not supported by
udev.

Problematic code:
```
LABEL="foo", LABEL="bar"
```
