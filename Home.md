#Philosophers

## What is this project
This is a required project in 42 Cursus' syllabus.

## Project description

## Allowed functions
memset, printf, malloc, free, write,
usleep, gettimeofday, pthread_create,
pthread_detach, pthread_join, pthread_mutex_init,
pthread_mutex_destroy, pthread_mutex_lock,
pthread_mutex_unlock

## Thread VS Process

Each one of a process’s threads has its own context: its own ID, its own stack, its own instruction pointer, it’s own processor register. But since all of the threads are part of the same process, they share the same virtual memory address space: the same code, the same heap, the same shared libraries and the same open file descriptors.

A thread’s context has a smaller footprint in terms of resources than the context of a process. Which means that it is much faster for the system to create a thread than it is to create a process. Switching from one thread to the other, compared to switching from one process to another is also quicker.

Threads don’t have the strict parent-child hierarchy that processes do. Rather, they form a group of peers regardless of which thread created which other thread. The only distinction the “main” thread has is being the first one to exist at the beginning of the process. This means that within the same process, any thread can wait for any other thread to complete, or kill any other thread.

Additionally, any thread can read and write to the same virtual memory, which makes communication between threads much easier than communication between processes.

## Notes

In order to see the result of a thread's doings, it has to be joined to the main thread.

## C functions overview

### memset
The C library function void *memset(void *str, int c, size_t n) copies the character c (an unsigned char) to the first n characters of the string pointed to, by the argument str.

    str − This is a pointer to the block of memory to fill.

    c − This is the value to be set. The value is passed as an int, but the function fills the block of memory using the unsigned char conversion of this value.

    n − This is the number of bytes to be set to the value.

memset is a common way to set a memory region to 0 regardless of the data type.

```

struct Size {
    int width;
    int height;
}

struct Size someSize;

memset(&someSize, 0, sizeof(someSize));

```

It's a way to simply set a portion of memory to a certain value.


### pthread_create
```
#include <[pthread.h](https://pubs.opengroup.org/onlinepubs/7908799/xsh/pthread.h.html)>

int pthread_create(pthread_t *thread, const pthread_attr_t *attr,
    void *(*start_routine)(void*), void *arg);

```

The pthread_create() function is used to create a new thread, with attributes specified by attr, within a process. If attr is NULL, the default attributes are used. If the attributes specified by attr are modified later, the thread's attributes are not affected. Upon successful completion, pthread_create() stores the ID of the created thread in the location referenced by thread. 

If successful, the pthread_create() function returns zero. Otherwise, an error number is returned to indicate the error. 

The thread is created executing start_routine with arg as its sole argument. If the start_routine returns, the effect is as if there was an implicit call to [pthread_exit()](https://pubs.opengroup.org/onlinepubs/7908799/xsh/pthread_exit.html) using the return value of start_routine as the exit status. Note that the thread in which main() was originally invoked differs from this. When it returns from main(), the effect is as if there was an implicit call to [exit()](https://pubs.opengroup.org/onlinepubs/7908799/xsh/exit.html) using the return value of main() as the exit status.

pthread_t is the data type used to uniquely identify a thread. It is returned by pthread_create() and used by the application in function calls that require a thread identifier.

The thread is created running start_routine, with arg as the only argument. If pthread_create() completes successfully, thread will contain the ID of the created thread. If it fails, no new thread is created, and the contents of the location referenced by thread are undefined.

### pthread_detach
tba

### pthread_join

`int pthread_join(pthread_t thread, void **value_ptr);`

The pthread_join() blocks the execution of a thread (the calling one) until another thread (the target thread) finishes, unless the target thread has already terminated. On return from a successful pthread_join() call with a non-NULL value_ptr argument, the value passed to [pthread_exit()](https://pubs.opengroup.org/onlinepubs/7908799/xsh/pthread_exit.html) by the terminating thread is made available in the location referenced by value_ptr. When a pthread_join() returns successfully, the target thread has been terminated. The results of multiple simultaneous calls to pthread_join() specifying the same target thread are undefined. If the thread calling pthread_join() is canceled, then the target thread will not be detached.
If successful, the pthread_join() function returns zero. Otherwise, an error number is returned to indicate the error. 

thread: the ID of the thread that this thread should wait for. The specified thread must be joinable (meaning not detached).

value_ptr: a pointer towards a variable that can contain the return value of the thread’s routine function (the start_routine function we supplied at its creation).

### usleep
The usleep() function suspends execution of the calling thread for (at least) usec microseconds.  The sleep may be lengthened slightly by any system activity or by the time spent processing the call or by the granularity of system timers. It returns 0 on success.  On error, -1 is returned, with [errno](https://man7.org/linux/man-pages/man3/errno.3.html) set to indicate the error.

### pthread_mutex_init
[https://linuxhint.com/gettimeofday_c_language/](https://linuxhint.com/gettimeofday_c_language/) 

`int pthread_mutex_init(pthread_mutex_t *mutex, const pthread_mutexattr_t *attr);`


The pthread_mutex_init() function initialises the mutex referenced by mutex with attributes specified by attr. If attr is NULL, the default mutex attributes are used; the effect is the same as passing the address of a default mutex attributes object. Upon successful initialisation, the state of the mutex becomes initialised and unlocked.

Attempting to initialise an already initialised mutex results in undefined behaviour. 

If successful, it returns zero.

### pthread_mutex_destroy
`int pthread_mutex_destroy(pthread_mutex_t *mutex);`

If successful, it returns zero.

### thread_mutex_lock
tba

### pthread_mutex_unlock
tba

### usleep
The usleep() function suspends execution of the calling thread for (at least) usec microseconds.  The sleep may be lengthened slightly by any system activity or by the time spent processing the call or by the granularity of system timers. It returns 0 on success.  On error, -1 is returned, with [errno](https://man7.org/linux/man-pages/man3/errno.3.html) set to indicate the error.

### gettimeofday
[https://linuxhint.com/gettimeofday_c_language/](https://linuxhint.com/gettimeofday_c_language/)


### pthread_attr_t struct

[http://www.qnx.com/developers/docs/qnxcar2/index.jsp?topic=%2Fcom.qnx.doc.neutrino.getting_started%2Ftopic%2Fs1_procs_thread_attr.html](http://www.qnx.com/developers/docs/qnxcar2/index.jsp?topic=%2Fcom.qnx.doc.neutrino.getting_started%2Ftopic%2Fs1_procs_thread_attr.html)

```

typedef struct {
    int                 __flags;
    size_t              __stacksize;
    void                *__stackaddr;
    void                (*__exitfunc)(void *status);
    int                 __policy;
    struct sched_param  __param;
    unsigned            __guardsize;
} pthread_attr_t;

```

Basically, the fields are used as follows:

```

__flags
    Non-numerical (Boolean) characteristics (e.g., whether the thread should run "detached" or "joinable"). 
__stacksize, __stackaddr, and __guardsize
    Stack specifications. 
__exitfunc
    Function to execute at thread exit. 
__policy and __param
    Scheduling parameters. 

```