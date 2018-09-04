STL has been developed using MATLAB 2018bPRE under MacOS High Sierra.

# Short-term things to fix

1. Can't make `dlsym` work to find the address of entry points under Linux.  Surprisingly it works simply for MacOS.  Have to `popen` a call to `nm` which is pretty horrible.
2. Deployment to Raspberry Pi is still a mess.  PackNGo doesn't include the source files from the `stl` folder.  `examples/threads` has a Makefile that works once all the files are in place, see comments in that file.
3. PackNGo puts a critical include file `tmwtypes.h` in a folder whose name is host OS specific, for MacOS, that's `MATLAB_R2018b.app`.  Makes it hard to create a generic Makefile.
4. The timer code compiles under Linux now but hasn't been tested.
5. Web server is starting to take shape.  GET with templates works.  Next steps are returning arbitrary data, retrieving GET arguments and handling POST requests.  See design and install details on this wiki.
6. Put all the individual STL functions into a single class as static methods.  That gives what looks like a package namespace, eg. stl.log().  This is already done for webserver API. Packages are not supported by Coder.
7. Put the webserver into its own thread called 'WEB'

# Longer term

Future development possibilities include:

1. Thread priority
2. Handling globals
3. Passing more complex arguments to threads, eg. structs
4. Add condition variables as an additional synchronization mechanism
5. Support thread cancelation points
6. Support thread exit, and getting that return value to the output of `thread_join`
7. Deallocate semaphores and mutexes
7. Log file redirection to a file or a system logger
8. Specify log file format
9. Function to control error action, exit or carry on.
10. Bound checking on all passed parameters, create/use an ASSERT macro
11. Turn off warnings about infinite loops
12. Put multiple thread definitions in the one file
13. Wrap a simple comms channel using JSON over TCP/IP.
14. Provide integration with a local webserver, have web CGI scripts interact with STL threads. A bit like Flask for Python.

Some of these likely bang up against limitations in MATLAB Coder and will not be achievable, eg. JSON functions do not (yet) support code generation.