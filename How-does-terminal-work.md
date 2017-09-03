# terminal.js

## terminal.js - Index

[[0 - Introduction|how-does-terminal-work#introduction]]

[[1 - class Base|how-does-terminal-work#class-base]]

[[2 - class LinuxSessionWrapper|how-does-terminal-work#class-linuxsessionwrapper]]

[[3 - class MetaShell|how-does-terminal-work#class-metashell]]

[[4 - class Shell|how-does-terminal-work#class-shell]]

[[5 - class Log|how-does-terminal-work#class-log]]

[[6 - class SpawnWrapper|how-does-terminal-work#class-spawnwrapper]]

## Introduction

This module was written and tested in JavaScript. If you prefer CoffeeScript, you can use `coffee` to translate the module. I used JavaScript because that is what I am comfortable with.

`terminal` is a module that I created for the atom-python-run module. Outside of this use, I see no real need or purpose for it. It determines the Operating System and sets a default value for the type of CLI, CLI execution option, and passes user defined arguments to be executed by the `ChildProcess` instance.

The whole point of this is to automate the process of creating the right type of `ChildProcess` for a given system. I wanted `atom-python-run` to be able to execute on any system I might use. This allows me to use this module on Windows, Mac OS X, and Linux based Operating Systems that support the Atom text editor.

`atom-python-run` executes your code in a Command Line Interface instance. Different Operating Systems use different CLI's. These CLI's might even require different commands. The code is executed and then paused by the `cp` module. `terminal` optionally logs `stdout` and `stderr` to the `console.log`.

I created classes based on functions that were grouped together by all working on the same object. Each object has a single function and outputs that object based on its input. The key to understanding how `terminal` works is to realize it has cascading side-effects. This will become clear later on. The easiest way to explain what terminal actually does is to just go through it and break it down.

[[-> goto index|how-does-terminal-work#terminaljs---index]]

## class Base

This is a special class and contains meta data used for a generic property called `object`. It has a method `set()` and a method `get()`. The `constructor` uses `Base`'s built-in `set()` method. The `isEmpty()` method is used to determine whether or not the `object` itself is empty. This will be our base, or root, class. All other classes inherent this class.

### Parameters

* base   - the base object
* source - a list of objects to be merged with `base`

### Object

```
class Base {
    constructor(base, ...source){
        this.set(base, ...source)
    }

    get() {
        return this.object;
    }

    set(base, ...source) {
        if (null == base) {
            this.object = new Object();
        } else if (null == source) {
            this.object = Object.assign({}, base);
        } else {
            this.object = Object.assign(base, ...source);
        }
    }

    isEmpty() {
        for(var property in this.object) {
            if(this.object.hasOwnProperty(property)) {
                return false;
            }
        }
        return JSON.stringify(this.object) === JSON.stringify({});
    }
}
```

### Usage

Now that we have our `Base` defined, we can test it out in `node`. Open a CLI instance, go to the working directory where `terminal.js` is located, and start `nodejs`.

```
$ pwd
/home/myUserName/.atom/packages/atom-python-run/lib
$ node
>
> terminal = require('./terminal')
{ Base: [Function: Base],
  LinuxSessionWrapper: [Function: LinuxSessionWrapper],
  MetaShell: [Function: MetaShell],
  Shell: [Function: Shell],
  Log: [Function: Log],
  SpawnWrapper: [Function: SpawnWrapper] }
>
> base = new terminal.Base()
Base { object: {} }
```

It is literally what it looks like. Instead of repeating my code every where, I encapsulated the common operations within this class. I needed to be able to set objects and retrieve objects. These objects are stored as the generic property named object. 

```
> base.set({'shell':'gnome-terminal'})
undefined
> base.get()
{ shell: 'gnome-terminal' }
> base.object
{ shell: 'gnome-terminal' }
```

You can pass as many objects as necessary. It's important to note that if you modify a object, you need to copy it and 
then append a new object to it; Otherwise it will be lost.

```
> base.set({'shell':'gnome-terminal'})
undefined
> base.get()
{ shell: 'gnome-terminal' }
> base.set({'option': '-x'})
undefined
> base.get()
{ option: '-x' }
```

In order to preserve the object, I did this instead.

```
> base.set(base.get(), {'option':['-x']})
undefined
> base.get()
{ shell: 'gnome-terminal', option: [ '-x' ] }
```

Obviously, I could have done something simpler like this.

```
> base.object.call = 'python'
'python'
> base.object
{ shell: 'gnome-terminal', option: [ '-x' ], call: 'python' }
```

### Summary

Regardless, in all instances, it's the same end result. I create a new `Object` instance and create a copy of any object passed to any `Base` instance. The `Base` instance is an abstract representation of what ever it may be. This allowed me to create objects on the fly in a more coherent and consistent manner.

I did this because I wanted each of the classes to have one object as its input and output. This allowed me to use arbitrary key/value pairs for each class which would ultimately only share the object passed between them. 

Everything else is accessible of course; however, this is unnecessary since each object instance is taken care of by its constructor. All that's required it to retrieve the object and pass it to the next one without ever having to explicitly call it.

[[-> goto index|how-does-terminal-work#terminaljs---index]]

## class LinuxSessionWrapper

This object determines the default shell, and the default shell option, by determining the users current desktop environment (or session) for Linux. This object applies to the Linux context alone.

### Parameters

None

### Object

```
class LinuxSessionWrapper extends Base {
    constructor() {
        super();
        let shell = this.setupDefaultShell();
        let option = this.setupDefaultOption(shell);
        this.set({
            'shell': shell,
            'option': option
        });
    };

    getSessionTerminal() {
        switch (process.env.GDMSESSION) {
            case 'ubuntu':
            case 'ubuntu-2d':
            case 'gnome':
            case 'gnome-shell':
            case 'gnome-classic':
            case 'gnome-fallback':
            case 'cinnamon':
                return "gnome-terminal";
            case 'xfce':
                return "xfce4-terminal";
            case 'kde-plasma':
                return "konsole";
            case 'Lubuntu':
                return "lxterminal";
            default:
                return null;
        }
    }

    getDesktopTerminal() {
        switch (process.env.XDG_CURRENT_DESKTOP) {
            case 'Unity':
            case 'GNOME':
            case 'X-Cinnamon':
                return "gnome-terminal";
            case 'XFCE':
                return "xfce4-terminal";
            case 'KDE':
                return "konsole";
            case 'LXDE':
                return "lxterminal";
            default:
                return "xterm";
        }
    }

    setupDefaultShell() {
        let shell = this.getSessionTerminal();

        if (null === shell) {
            shell = this.getDesktopTerminal();
        }

        return shell;
    }

    setupDefaultOption(shell) {
        // determine the shells default execution option
        switch (shell) {
            case 'gnome-terminal':
            case 'xfce4-terminal':
                return "-x";
            case 'konsole':
            case 'lxterminal':
            default:
                return "-e";
        }
    }
};
```

The environment variable `GDMSESSION` is checked first. If that does NOT yield a value, the environment variable `XDG_CURRENT_DESKTOP` is checked. If that fails as well, the default graphical shell, `xterm`, is used instead.

The value yielded from the `shell` is then used to determine the option. These values are then `set()` to its built-in `object` property for later access.

### Usage

```
$ node
> 
> terminal = require('./terminal')
{ Base: [Function: Base],
  LinuxSessionWrapper: [Function: LinuxSessionWrapper],
  MetaShell: [Function: MetaShell],
  Shell: [Function: Shell],
  Log: [Function: Log],
  SpawnWrapper: [Function: SpawnWrapper] }
> 
> session = new terminal.LinuxSessionWrapper()
LinuxSessionWrapper { object: { shell: 'gnome-terminal', option: '-x' } }
> 
> session.object
{ shell: 'gnome-terminal', option: '-x' }
```

### Summary

The only reason this object exists is to assist in determining the default `shell` and default execution `option` for that `shell`. There are no arguments passed to the `constructor` and the `constructor` takes care of the generic `object`s creation.

[[-> goto index|how-does-terminal-work#terminaljs---index]]

## class MetaShell

### Parameters

### Object

### Usage

### Summary

[[-> goto index|how-does-terminal-work#terminaljs---index]]

## class Shell

### Parameters

### Object

### Usage

### Summary

[[-> goto index|how-does-terminal-work#terminaljs---index]]

## class Log

### Parameters

### Object

### Usage

### Summary

[[-> goto index|how-does-terminal-work#terminaljs---index]]

## class SpawnWrapper

### Parameters

### Object

### Usage

### Summary

[[-> goto index|how-does-terminal-work#terminaljs---index]]