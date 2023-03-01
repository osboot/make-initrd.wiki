# -Wincomplete-rules

Warn when a rule is not finished and has no action. This rule has no effect on
the system.

Problematic code:
```
ACTION=="add", SUBSYSTEM=="block", ENV{DEVTYPE}=="disk"
```
