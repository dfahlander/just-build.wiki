# --watch explained

Babel has it, buble has it, tsc has it, rollup has it, webpack has it. It's a great
flag that makes the build-system start watching for file changes once it is finished building. On any
change, these tools can incrementially build the library.

just-build never watches for file system changes by itself. Instead it delegates that feature to the
favourite build tool you use. What just-build is good at, is invoking post build-steps whenever a
build is complete no matter if it is incremential or not.

If a tool support --watch, you append `[--watch 'X']` at the end of
the command. Then, when you execute `just-build --watch`, it will add `--watch` to each command marked with [--watch 'X'], start
listening for 'X' from the stdout and yield the rest of the flow whenever 'X' comes out. 'X' is the part of
a string that a build tool prints out whenever it is finished with rebuilding the lib. For tsc, it is
'Compilation complete.'. For rollup, you're safe with 'watching'. To find out the string to use, test
your tool with --watch and see what output it prints out when it is finished.

# Sample

*package.json*

```json
{
    "name": "my-library",
    "version": "1.0.0",
    "main": "dist/index.js",
    "scripts": {
        "build": "just-build",
        "watch": "just-build --watch",
        "test": "mocha test/"
    },
    "just-build": {
        "default": [
            "just-build myApp",
            "just-build test"
        ],
        "myApp": [
            "tsc [--watch 'Compilation complete.']",
            "rollup -c",
            "uglifyjs dist/index.js -m -c -o dist/index.min.js --source-map dist/index.min.js.map  --in-source-map dist/index.js.map",
            "bash tools/replace-version.sh dist/index.js",
            "node tools/replace-date.js dist/index.min.js"
        ],
        "test": [
            "tsc --project test [--watch 'Compilation complete.']",
            "echo \"Foo Bar\""
        ]
    }
}
```

Then to build the default flow, type:

```
npm run build
```

The above command will build the default task, which in its turn will build both myApp and test.
This will result in the following sequence:

1. tsc
2. rollup -c
3. *...the rest of commands in "myApp"*
4. tsc --project test
5. echo "Foo Bar"

To run in watch mode:

```
npm run watch
```
*or:*
```
npm run build -- --watch
```
*Notice the stand-alone "--"! It tells npm run to pass remaining args to script.*

Any of the above commands will build the two targets with the ability to watch them both! If you want
to understand how this works, this is the flow that is executed:

    1. tsc --watch
    2. Whenever stdout from tsc --watch emits "Compilation complete.", execute the following flow:
        1. rollup -c
        2. uglifyjs...
        3. bash... and node ...
        4. At this point, everything in the "myApp" target is built. Then it will continue by invoking the next target 'test':
        5. tsc --project test --watch
        6. Whenever stdout from tsc --project test --watch emits "Compilation complete.", execute following:
            1. echo "Foo Bar"
            2. At this point, everything in the "test" target is build. It will now output
               'just-build test done.' to stdout.

Notice that the script starts by invoking commands sequencially, but as soon as it reaches a command marked with
[--watch], it will start listen to stdout of that process in parallell with continuing the flow.

So in the end, it will keep two tsc processes alive - both the one that listens for changes in the source of myApp, but also listen for changes in test.

On any change in the apps source, the test tsc process will be killed and the flow will re-run from `rollup -c` and forth. Then it will kick-in the tsc that listens for changes in test again.

On any change in the apps test code, the test tsc process will wake up and the flow will re-run from `echo "Foo Bar"`.

To just build myApp:

```
npm run build myApp
```

To build myApp and start watching:

```
npm run build myApp -- --watch
```

or:

```
npm run watch myApp
```

# PATH env variable

Node's "npm run ..." has the feature of adding the local 'node_modules/.bin' to the PATH variable so that locally installed binary modules are included.
This will also be true when invoking 'just-build' outside of npm. 'just-build' will make sure that
node_modules/.bin is part of PATH before executing.

# Working Directory
The working directory will always be the package root at the beginning of each target no matter where
the user stand when executing the script, or whether a task in a previously run script has changed
directory.

# Supported Shell
This script is very simple and will only use [child_process.spawn()](https://nodejs.org/api/child_process.html#child_process_child_process_spawn_command_args_options)
to execute each CLI command in your build targets. This is almost always true (see *Special Treatment of Certain Command Strings* below). What this means is that
it will execute cmd on windows and bash or sh on *nix, so you should not invoke env-variables or rely on bash-specific
features in your commands. If that is required, launch `bash <your-script.sh>` on a line and do the advanced bash-
things in your-script.sh instead. Windows-users using git-bash have bash.exe in their path, so it can work on
windows too.

# Special Treatment of Certain Command Strings
Each command listed is passed to [child_process.spawn()](https://nodejs.org/api/child_process.html#child_process_child_process_spawn_command_args_options)
except the following specialities:

* "just-build"  - If a line begins with "just-build", it will shortcut it to call itself recursively without spawning a new process. It will also automatically append nescessary `[--watch ...]` arguments, so you don't need to add them there.
* "cd"  - If a line begins with "cd" the script will invoke process.chdir on the rest. Invoking [child_process.spawn()](https://nodejs.org/api/child_process.html#child_process_child_process_spawn_command_args_options)
would have no effect.
* "NAME=VALUE" - You may set an environment variable like NODE_ENV="production" on a single line
* "#" - Hash signs and everything that comes after are ignored.
* "[--watch <grep-string>]" - If a line has a substring "[--watch .*]", it will be omitted unless --watch was given to the just-build itself.
    If so, it will only use "--watch" part (not "[", "]" or the grep-string). Then, it will start listening for *grep-string* and when a line contains it, it will launch a new child-process that continues the rest of the flow while still keeping the orig process alive listening for more *grep-string* occurrancies.
* &lt;locally installed binary&gt;  - If a binary could be resolved under your local node_modules/.bin, it will be executed using child_process.fork() instead of child_process.spanwn() to optimize resources.
* node	- If you execute a JS script using `node scripts/myscript.js` the script will be executed using child_process.fork() instead of child_process.spanwn() to optimize resources.

# Recursive use
As the sample shows, you can have a main task calling sub tasks by invoking `just-build task_name`.
It is used to recursively invoke that list of commands. Also works in --watch mode.

# Automatic Cancellation of tasks
If you have several commands containing [--watch ...], or if you are building the watch mode will execute parallell
processes for watching (as you can read out from the flow explanation of the sample).

The script will kill any started process and cancel the task if something of the following happens:

1. The user cancels the just-build script itself.
2. A command with [--watch ...] in it is triggered while still executing the continous flow.

The first bullet is just due to that we execute child processes, and the system will make sure they are killed when
main process is.

The second bullet makes sure that it is time to re-run the trailing flow because one source file has changed. Would
be waste of resources and also volatile to continue rollup while the files being rolled up are changing.

So if we take the sample where typescript (tsc) is executed with --watch at the first command, followed by
rollup, uglifyjs and some custom scripts, let's say it is in the middle of rollup while user saves a new version of a
source file. Then rollup will get killed immediately and restarted from scratch.

