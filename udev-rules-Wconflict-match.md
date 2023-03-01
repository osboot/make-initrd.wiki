# -Wconflict-match

Warn when a checks in the rule has opposite conditions or same variable is
tested on different values.

Problematic code:
```
ACTION=="add", ACTION!="add", RUN+="/bin/true"
```
or
```
ACTION=="add", ENV{DEVTYPE}=="disk", ENV{DEVTYPE}=="partition", RUN+="/bin/true"
```
