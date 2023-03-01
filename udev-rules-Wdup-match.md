# -Wdup-match

Warn when there are duplicate checks in a rule. This most likely indicates a
typo.

Problematic code:
```
ACTION=="add", SUBSYSTEM=="sound", ACTION=="add", RUN+="/bin/true"
```
