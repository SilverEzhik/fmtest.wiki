The local file system layer implements the FS interface for, you guessed it, your local file system.

It implements the folder watcher using [fsnotify](https://github.com/fsnotify/fsnotify), and the rest via wrappers for Go's standard library.

