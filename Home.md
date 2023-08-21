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

# memset
The C library function void *memset(void *str, int c, size_t n) copies the character c (an unsigned char) to the first n characters of the string pointed to, by the argument str.

    str − This is a pointer to the block of memory to fill.

    c − This is the value to be set. The value is passed as an int, but the function fills the block of memory using the unsigned char conversion of this value.

    n − This is the number of bytes to be set to the value.

memset is a common way to set a memory region to 0 regardless of the data type.

``struct Size {`
`
    ``int width;``
    ``int height;``
`
`}``

``struct Size someSize;``

``memset(&someSize, 0, sizeof(someSize));``

It's a way to simply set a portion of memory to a certain value.


# usleep
tba

# gettimeofday
tba

# pthread_create
tba

# pthread_detach
tba

# pthread_join
tba

# pthread_mutex_init
tba

# pthread_mutex_destroy
tba

# thread_mutex_lock
tba

# pthread_mutex_unlock
tba
