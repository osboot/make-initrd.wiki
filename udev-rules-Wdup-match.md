# -Wdup-match

Warn when there are duplicate checks in a rule. This most likely indicates a
typo.

Udev sorts all the conditions and actions in the rule so that the checks are at
the beginning of the rule. Therefore, having two identical checks does not make
any sense.

Problematic code:
```
ACTION=="add", SUBSYSTEM=="sound", ACTION=="add", RUN+="/bin/true"
```
