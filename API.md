|MATLAB function | Purpose | POSIX reference |
|---|---|---|
|argc | Get number of command line arguments | |
|argv | Get command line argument | |
|stllog | Print to log | |
|launch | Create a thread | [`pthread_create`](http://man7.org/linux/man-pages/man3/pthread_create.3.html) |
|cancel | Cancel a thread | [`pthread_cancel`](http://man7.org/linux/man-pages/man3/pthread_cancel.3.html) |
|join | Wait for thread to complete | [`pthread_join`](http://man7.org/linux/man-pages/man3/pthread_join.3.html) |
|semnew | Create semaphore | [`sem_create`](http://man7.org/linux/man-pages/man3/sem_open.3.html) |
|sempost | Post semaphore | [`sem_post`](http://man7.org/linux/man-pages/man3/sem_post.3.html) |
|semwait | Wait for semaphore | [`sem_wait`](http://man7.org/linux/man-pages/man3/sem_wait.3.html) |
|mutex | Create a mutex | [`pthread_mutex_create`](http://man7.org/linux/man-pages/man3/pthread_mutex_create.3p.html) |
|mutlock | Lock a mutex | [`pthread_mutex_lock`](http://man7.org/linux/man-pages/man3/pthread_mutex_lock.3p.html) |
|mutunlock | Unlock a mutex | [`pthread_mutex_unlock`](http://man7.org/linux/man-pages/man3/pthread_mutex_unlock.3p.html) |
|timer | Periodically set semaphore | [`timer_create`](http://man7.org/linux/man-pages/man2/timer_create.2.html) |

Each operation is defined by a short file `stl/*.m` which essentially wraps a function defined by `stl.c` which is called using `coder.ceval`.

## Threads

Each additional thread must be defined in a separate m-file. This is a limitation of MATLAB Coder &ndash; each thread has to be in a separate file (an "entry point function").

If the function returns then the thread is terminated.  Typically a thread would be a loop, perhaps even an infinite loop.  The loop must contain some blocking operation such as waiting for:
*  a semaphore or mutex
*  a read or write transaction to some device (serial port, I2C etc.)
*  a Linux system call.

| _This is not a cooperative threading environment, threads that do busy/wait polling will be preempted by the scheduler_|
|---|

When a thread is launched we can pass a uint32 to the thread function.  To do this we need to declare a `uint32` argument to `codegen` using
```matlab
codegen ... thread.m -args uint32(0) ...
```

## Semaphores

Semaphores are used to allow threads to block or enable other threads.  For the specific case of protecting a shared resource use a mutex.

`id = semaphore(name)` returns the id of a new semaphore, initially not raised.

`semwait(id)` blocks the thread until the semaphore is raised.

`semwait(id,true)` tests if the semaphore is raised without blocking.  If the semaphore is raised it returns `true` and takes the semaphore, otherwise it returns `false`.

`sempost(id)` the semaphore is raised and all threads which are waiting on the semaphore are awakened.

## Mutexes

Mutexes are a good tool to protecting a resource shared by multiple threads.  Only one thread at a time can lock the mutex.

`id = mutex(name)` returns the id of a new mutex, initially unlocked.

`mutlock(id)` blocks the thread until the mutex is unlocked and then this thread locks it.

`mutlock(id,true)` tests if the mutex can be locked, without blocking.  If the mutex is unlocked it returns `true` and locks the mutex, otherwise it returns `false`.

`mutunlock(id)` the mutex is unlocked and it is available for other threads to lock.

## Timers
A timer (Linux only) periodically posts a semaphore at a periodic interval.  This is useful for periodic tasks where regularity is important (minimize jitter) and where the execution time is variable.

`id = timer(name, interval, sem)` creates a new timer that fires every `interval` seconds (a double) and posts the semaphore `sem`.


|This capability is not available for MacOS, see [discussion here](https://stackoverflow.com/questions/27473964/is-mac-os-x-posix-incompliant-timer-settime).  A workaround is to use `sleep` within a thread loop, but this can lead to timing jitter and drift.|
|---|


## STL function summary

The following table lists all STL functions.  Where relevant there is a pointer to details of the underlying POSIX function.


# Implementation details
## Design principles

STL supports a useful subset of POSIX functionality: threads, semaphores and mutexes.  Each of these objects is referenced by a small integer handle. The actual POSIX object are kept in arrays within `stl.c`, the maximum number of threads, semaphores and mutexes (currently 8) can be adjusted by parameters in `stl.c`.

All objects have string names (MATLAB character arrays) to assist in debugging, these are shown in the log message stream.

When a resource is freed its STL handle is recycled.

Object | Handle range | Comment|
|---|---|---|
|thread | 0 | _main thread_ |
|thread | 1 &rarr; `NTHREADS`-1 | _user threads_ |
|semaphore | 0 &rarr; `NSEMAPHORES`-1 ||
|mutex | 0 &rarr; `NMUTEXS`-1 ||
|timer | 0 &rarr; `NTIMERS`-1 ||

An error is thrown if attempting to allocate, at any one time, more objects than the current maximum.



