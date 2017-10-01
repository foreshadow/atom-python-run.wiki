# Quick Start Guide

## About atom-python-run

This package tells atom to make a system call which then executes your program for you.

Learning how this module works is done best by understanding how the command line interface works. So I sincerely hope you're comfortable with it; or, at the very least, willing to work with it. All my examples will utilize the command line when available.

## Prerequisite

You'll want both Python and Node installed while you develop because it will ease the development process and allow easier investigation while debugging. I've found atoms debugging features to be limited in ability and even cryptic at times.

```
apm  >= 1.18.1
npm  >= 3.10.10
node >= 6.9.5 x64
python >= 2.7.12
git >= 2.7.4
```

## How to access the command line

Windows 

* `win + r` 
* type in `cmd` 
* press enter

Mac OS X 

* `cmd + space` 
* type in `terminal` 
* press enter

Linux 

* open your preferred terminal

## `atom-python-run`s default directory

Windows

* `%USERPROFILE%\.atom\packages\atom-python-run`

Mac OS X and Linux

* `${HOME}/.atom/packages/atom-python-run`

## `atom-python-run`s directory structure

An overview of the core directory structure for the `atom-python-run` package

```

$ tree atom-python-run/
atom-python-run - package name and directory
├── CHANGELOG.md
├── cp ------------------------ the cp python module
│   ├── cp -------------------- the cp source module
│   │   ├── fnp.py ------------ discerns whether the given string is a valid path/file name
│   │   ├── __init__.py ------- required by each module according to python docs
│   │   ├── lexer.py ---------- analyzes arguments given to cp and sets them to a `namespace`
│   │   └── parse.py ---------- scans the `namespace` and executes according to `namespace`s configured parameters
│   └── main.py --------------- the main executable
├── keymaps
│   └── atom-python-run.json
├── lib
│   ├── atom-python-run.js ---- the module loaded and executed by atom
│   └── terminal.js ----------- creates a default process call according to operating system
├── LICENSE.md
├── package.json
└── README.md

4 directories, 12 files
```

## Setting the directory to the package in the terminal window

Windows

```
cd .\ -> is the current relative path
cd ..\ -> is the relative parent directory path
cd C: -> is the current relative path
cd C:\ -> is the absolute path
```

Accessing the `atom-python-run` package on Windows

```
C:\> cd {path-goes-here}
    or
C:\> cd %userprofile%\.atom\packages\atom-python-run
```

## Accessing the debugger

**Node**

Access the desired directory

```
$ pwd
${HOME}/.atom/packages/atom-python-run
$ cd lib/
$ pwd
${HOME}/.atom/packages/atom-python-run/lib
$ ls -l
total 20
-rw-rw-r-- 1 $USER $USER 5347 Sep 27 16:39 atom-python-run.js
-rw-rw-r-- 1 $USER $USER 9064 Sep 27 16:39 terminal.js
$ which node  # I use `nvm`, so it shows me `nvm`s path to `node`
${HOME}/.nvm/versions/node/v6.11.2/bin/node
```

Then activate the debugger using `node`

```
$ node debug terminal.js
< Debugger listening on [::]:5858
connecting to 127.0.0.1:5858 ... ok
break in terminal.js:1
> 1 'use strict';
  2 
  3 
debug>
```

**Python**

Access the desired directory

```
$ ll
total 8.0K
drwxrwxr-x 2 $USER $USER 4.0K Sep 27 16:39 cp/
-rw-rw-r-- 1 $USER $USER 2.0K Sep 27 16:39 main.py
$ pwd
${HOME}/.atom/packages/atom-python-run/cp
$ python -V
Python 2.7.12
```

Then activate the debugger using `python`

```
$ python -m pdb main.py 
> /home/th3ros/.atom/packages/atom-python-run/cp/main.py(28)<module>()
-> from __future__ import absolute_import
(Pdb)
```

## Accessing `atom`s console

Windows and Linux

* Open `atom`
* `Ctrl + Shift + I`
* Click the `console` tab

Mac OS X

* Open `atom`
* `Cmd + Alt + I`
* Click the `console` tab