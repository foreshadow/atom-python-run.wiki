# Learning by example with `terminal`
```
'use strict';

const terminal = require('./terminal');

let object = {
    'log': true,
    'cp': true,
    'options': {}, // if the object is empty, `spawn.tty` will create a default object in its place
    'args': [
        'python',
        `${process.env.HOME}/Documents/Python/hello.py`
    ]
}

// if a path is missing, it will create a default absolute path in its place
// here, we pass a relative path for the `shell` instance instead
let shell = new terminal.Shell(`${__dirname}/../cp/main.py`);

let spawn = new terminal.SpawnWrapper(shell.object);

// before we call the `terminal` instance, we can customize it instead...
// note that the shell will have a default value, but we are changing it here
// the named terminal should be in the OS's PATH environment variable; it can also be a path if it isn't.
spawn.object.shell = 'terminator';
spawn.object.option = '-x';

// when we call the terminal instance, it will use terminator instead of the default value
// i call it process because it is a process with its own PID designated by the OS
let process = spawn.tty(object);

process.unref();
```