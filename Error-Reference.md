# Error messages:

## [--watch] is redundant for just-build

If you invoke just-build recursively, you should not use [--watch]. just-build is treated specifically to import the commands from the referred tasks and apply --watch flag automatically.
