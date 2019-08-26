1. Update the version in the following block in the root `Makefile`:

```
# Main app configuration
APPVERSION_M=0
APPVERSION_N=8
APPVERSION_P=0
```

2. `git add Makefile && git commit -m "Bump version to: 0.8.0" && git tag v0.8.0`
3. Verify what you just committed
4. `git push && git push --tags`