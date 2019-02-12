Save the following as `rz` in `PATH`, type `sz <file>` without <kbd>Enter</kbd> and run `rz` in `^@`.

```
#!/bin/sh
echo
exec /opt/local/bin/rz "$@"
```
