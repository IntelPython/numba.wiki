This page contains steps for updating IntelPython/numba to new version of numba.

1. Push `releaseX` branch from https://github.com/numba/numba to https://github.com/IntelPython/numba.
1. Push tag https://github.com/numba/numba to https://github.com/IntelPython/numba.
1. Move patches for the last `releaseX-1` to `releaseX` and create branch `releaseX-patched`.
```bash
git log --oneline release0.52..release0.52-patched
```
1. Try to remove and reorganize patches if possible.
1. Make `releaseX-patched` a default branch.