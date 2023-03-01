# -Wunsed-labels

Warn when there is a `LABEL` in the rules file for which there is not a single
`GOTO`. This may be a forgotten rule or the result of a typo.

Problematic code:
```
ACTION=="add", SUBSYSTEM=="sound", RUN+="/bin/true"
LABEL="point"
```
