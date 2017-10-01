# How does `cp` work?

## cp - Index

[[0 - Introduction|how-does-cp-work#introduction]]

[[1 - class FileNamePattern|how-does-cp-work#class-filenamepattern]]

[[2 - class Lexer|how-does-cp-work#class-lexer]]

[[3 - class Parser|how-does-cp-work#class-parser]]

[[4 - main.py|how-does-cp-work#main.py]]

[[5 - Summary|how-does-cp-work#summary-5]]

## Introduction

If you haven't already, you may want to take a look at the [[Overview|overview]], [[Getting Started|getting-started]], and [[What is cp?|what-is-cp]] sections before getting started with this page. 

They explain, in a tutorial like fashion, how to get started and may answer any other basic questions you may have. They also set the foundation for the rest of the API descriptions.

Please note that this API is always subject to change if and when a better solution is committed. Think of the code as a guideline rather than a rule of thumb. 

This documentation may or may not reflect the current state of the repository. However, the general ideas should remain alive.

I do dive in to weeds on this one and this is all pretty basic stuff as it is. If you haven't learned this stuff already, or failed to have a solid grasp on what was going, this should clear things up for you.

I chose not to use `python`s [argparse](https://docs.python.org/2/library/argparse.html) and [re](https://docs.python.org/2/library/re.html) modules for a few reasons. 

As far as `re` goes, I needed something that looked for an exact range of patterns. Looking for anything that starts with a `[\w\.]` is pretty basic, but will also match anything. I'm looking for particular sets of strings. `re` makes it fast when I compile and use a single regular expression and match a large set against it to find matches. That really wasn't needed here. It's overkill and fails to do the job of matching a file name pattern. That's where the `fnp.py` module comes in to play.

As with `argparse`, it was a similar story. I like `argparse` a lot and have used it a few times. However, it's overkill and processing sub-options became overly convoluted quickly. I also couldn't allow just anything to arbitrarily get passed to `cp`, but needed the flags to execute under particular contexts. That's where `lexer.py` and `parse.py` come in to play.

`main.py` just puts it all together in a coherent manner. We'll cover all of that here in detail on how and why it may work a particular way. If you think you have a better approach, make a pull request, and update this wiki.

Now, off to the weeds.

[[-> goto index|how-does-cp-work#cp---index]]

## class FileNamePattern

Make sure to take a glance at the `fnp.py` source file before going through this section. It'll be easier to follow along and make sense of what is happening. The source file explains my rationale behind the module.

### Parameters

* charset - a character set or string

### Object

```
class FileNamePattern(Base, Grammar, Scanner):
    def testHasFileName(self):
        if self.endsWithPathSep():
            return False
        return self.pathIsValid()

    def testDisplayPath(self, label, path):
        print("{}:".format(label), "{}:".format(self.testHasFileName()), path)

    def hasFileName(self):
        if isdir(self._charset):
            return False
        return self.pathIsValid()

    def displayPath(self, label, path):
        print("{}:".format(label), "{}:".format(self.hasFileName()), path)
```

### Usage

We're going to dive right in to things. We can load up the module in python like so.

```
$ pwd
/home/th3ros/Documents/Github/atom-python-run/cp
$ python
Python 2.7.12 (default, Nov 19 2016, 06:48:10) 
[GCC 5.4.0 20160609] on linux2
Type "help", "copyright", "credits" or "license" for more information.
>>> from cp.fnp import FileNamePattern, filenames, winpaths, nixpaths
>>> FileNamePattern
<class 'cp.fnp.FileNamePattern'>
```

To see what it does and how it behaves, we can create an object called `fnp` to access its methods and generate some output.

```
>>> fnp = FileNamePattern()
>>> fnp
<cp.fnp.FileNamePattern object at 0x7f44a79ab6d0>
```

In `.atom/packages/atom-python-run/cp/cp/fnp.py`, On `line 179`, you'll see a `main()` function. You can see how the fnp object might be used in a particular context. I used the `main()` function for testing. That's what we'll do here too.

```
from sys import platform
def main():
    fnp = FileNamePattern()
    if platform == 'win32':
        pathlist = filenames + winpaths
    else:
        pathlist = filenames + nixpaths
    print("Label: Valid file name: File path")
    for p in pathlist:
        fnp.setCharSet(p)
        fnp.testDisplayPath('Path', p)
```

This is what my output looks like.

```
>>> main
<function main at 0x7f44a79479b0>
```

The idea is see the logic on how its set up and used. I use a dummy `list` object full of strings of dummy file paths. `filenames` is a variable representing one of this dummy `list` objects.

```
filenames = [
    "filename",
    ".filename",
    "_filename",
    "file name",
    ".file name",
    "_file name",
    "filename.ext",
    ".filename.ext",
    "_filename.ext",
    "file name.ext",
    ".file name.ext",
    "_file name.ext"
]
```

If it's a windows `platform`, then we'll concatenate the `list`s `filenames` and `winpaths` to one another. Otherwise we can just concatenate it to `nixpaths`. 

This gives a new variable called `pathlist`. Now we can just iterate through `pathlist` and set the `fnp` object as needed using the `fnp.setCharSet` method. 

Then we tell `fnp` to to display the result to `stdout` by using the `fnp.testDisplayPath` method.

Let's see what happens when we execute `main()`. Note that because I am running a Linux system, my output may differ from yours and that's okay. This is a cross platform module and I took those differences in to consideration.

```
>>> main()
Label: Valid file name: File path
Path: True: filename
Path: True: .filename
Path: True: _filename
Path: True: file name
Path: True: .file name
Path: True: _file name
Path: True: filename.ext
Path: True: .filename.ext
Path: True: _filename.ext
Path: True: file name.ext
Path: True: .file name.ext
Path: True: _file name.ext
Path: False: .
Path: False: ./
Path: False: ../
Path: True: ./.
Path: True: ../.
Path: True: ./_
Path: True: ../_
Path: True: ./.filename
Path: True: ../.filename.ext
Path: True: ./_filename
Path: True: ../_filename.ext
Path: True: ./filename
Path: True: ../filename.ext
Path: True: ./somedir/.filename
Path: True: ../somedir/.filename.ext
Path: True: ./somedir/_filename
Path: True: ../some/dir/path and name/_filename.ext
Path: True: ./some/dir/path and name/filename
Path: True: ../some/dir/path and name/filename.ext
Path: False: /
Path: True: /.
Path: True: /_
Path: True: /.filename
Path: True: /.filename.ext
Path: True: /_filename
Path: True: /_filename.ext
Path: True: /home
Path: False: /home/
Path: True: /home/username
Path: True: /home/username/some dir
Path: False: /home/username/some dir/
Path: True: /home/username/some dir/path
Path: True: home/username/some dir/path
Path: False: home/username/some dir/path/
Path: True: .home/username/some dir/path
Path: False: .home/username/some dir/path/
Path: True: ..home/username/some dir/path
Path: False: ..home/username/some dir/path/
Path: True: /home/username/some dir/path/.
Path: True: /home/username/some dir/path/_
Path: True: /home/username/some dir/path/.filename
Path: True: /home/username/some dir/path/.filenameext
Path: True: /home/username/some dir/path/_filename
Path: True: /home/username/some dir/path/_filename.ext
Path: True: /home/username/some dir/path/filename
Path: True: /home/username/some dir/path/file name
Path: True: /home/username/some dir/path/filename.ext
Path: True: /home/username/some dir/path/file name.ext
```

### Summary

Let's dig a little deeper to see what's really going on here. First we'll set our own dummy path.

```
>>> fnp.setCharSet('.home/username/some dir/path')
```

So far, so good. Now we want to see if it is valid. We can use the method `fnp.testHasFileName()` to test for it. In production, `fnp.hasFileName()` should be used instead.

```
>>> fnp.testHasFileName()
True
```

It just returns False if the path isn't valid.

```
>>> fnp.setCharSet('..home/username/some dir/path/')
>>> fnp.testHasFileName()
False
```

That's really all this module does. It validates a path to a file based on the strings pattern. It can act as a shallow filter, or a light check.

[[-> goto index|how-does-cp-work#cp---index]]