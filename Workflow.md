Andy Keep wrote [this in the Chez Scheme mailing list](https://groups.google.com/d/msg/chez-scheme/KEHVjcsbXHg/Bo3FUMktAwAJ):

Hey Jon,

Thanks for the link, it was helpful to have your changed code test my memory :)

So, part of the trick of compiling a boot-strapped compiler, when you’ve changed to compiler is that you need to build the new compiler with the old compiler in a way that doesn’t corrupt the old compiler as it is trying to compile the new compiler.

To this end, we use Chez as a cross compiler, to build the new boot files with an older compiler as though we were building it for another platform.  The trick for this is to first build and checkin a working compiler, then use the Mf-cross makefile in the $mt/s directory.

When I did this, I found a few problems… I fixed one, but I’ll leave the next (tougher) one for you.

Here’s what you’ll need to do:

0. make sure your changes are checked in to your fxpopcount branch!!

1. checkout the master branch and build yourself a compiler for your machine type.  On my machine (macOS) this 
looks like:

```
$ git checkout master
$ ./workarea a6osx a6osx-good
$ cd a6osx-good/c
$ make                                        # build the C runtime
$ cd ../s                                       # you should be in a6osx-good/s now
$ make allx                                 # build the “good” compiler with the master code
```

2. Use “checkin” to put your boot files and binaries in the root directory

```
$ cd ../..                                       # you should be at the root of the ChezScheme directory now
$ ./checkin a6osx-good
```

checkin will ask you some questions, and you should answer yes to them (we didn’t update the log, but then we didn’t change anything, so that’s cool.

Now you’ve got a good compiler checked in, and you can move back to your fxpopcount branch:

3. checkout the fxpopcount branch

```
$ git checkout fxpopcount
$ cd a6osx/s                                 # I’m assuming you’ve just got a normal machine type directory
$ make -f Mf-cross m=a6osx xm=a6osx
```

This will load the compiler we built in step 1 and checked in in step 2, to build the compiler with your new feature.
