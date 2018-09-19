Welcome to the simple-threads-coder wiki!

This is a software resource that lets you add threads, semaphores, mutexes, timers and a simple web server to MATLAB code deployed using Coder, ie. exported as C.  It can run under Linux and MacOS. Windows operation should be possible but I don't have the tools to compile and test. It goes someway to allowing MATLAB to be used for embedded control on a platform like a RaspberryPi or BeagleBone.

There are essentially two components:
1. STL that provides POSIX threads, semaphores, mutexes and timers defined by this [[API|POSIX API]].
2. Webserver than provides templating, conditional HTML, access to GET and POST parameters [[API|Web Server API]], and depends on STL.