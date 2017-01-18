```
just-build [<options>] [<tasks>]
```

## Options

```
    -w --watch   Any command including "[--watch '.*']" will be executed with the
                 --watch flag and the process will start listening for whenever stdout
                 will output the given substring. Whenever it does, it will emit the
                 rest of the flow.

    -p --package Path to an npm package root (or a json file containing "just-build" 
                 attribute). If a directory is given, it's package.json will be read 
                 instead of the current package's package.json. If a .json file is
                 given, that file will be parsed for "just-build" attribute just like
                 package.json is read.
```

## Tasks

Name one or several tasks [configured in package.json](Configuration) under "just-build" attribute. If no task name is given, it will try lookup a task named "default".


