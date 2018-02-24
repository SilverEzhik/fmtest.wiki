We should define an interface for file system operations that'd be nice to support.

The way I see it, there are two types of operations in a File Manager:

### FS-specific

Operations that involve actually interacting with the file system, such
as copying and so on.

### "meta" operations

Operations composed of these FS-specific operations, such as Undo/Redo.
For example: Inverse of move is move (in the other direction). Inverse of copy is trash.

These are handled on the FM side, and so don't need to be defined per-FS.

# The interface

## FS navigation tools.

### Folder

A folder object is used to:

* Get contents of a folder
* Subscribe to updates to a folder

```go
GetFolder(path string) (Folder, error)

type Folder interface {
	Path() string
	Contents() map[uid]File //need to decide what the uid actually is. uint64 in local fs 
	Watch() chan bool // ping channel if folder contents changed
	Close()           // get rid of a folder's watcher
}
```

### File 

File objects are used to get information about individual objects in the file system (including folders)

We only bother with basic features that FileInfo gives (name/size/last modify date/write permissions).

The file interface is a simpler version of the os.FileInfo interface. File permissions are an interesting story, and standard UNIX-style permissions are not flexible enough for things like cloud file systems.

So far, the approach is to completely omit permission management, besides checking for read/write permissions.

```go
Stat(path string) (File, error)

type File interface {
	Name() string
	Size() int64
	ModTime() time.Time
	IsDir() bool
}
```

## File system operations and actions

Everything besides the navigation tools is based on file paths.

### Copy and move

Moving/copying files in a GUI is done through copy/paste or drag and drop. You can have multiple files selected, yes, but there will be a single destination for them. So it would be nice to have file management functions that take in multiple source paths and one destination path. This does come with the problem of handling things like changing the name of the destination parameter. 

For now, continuing with the idea of using pairs of source-destination paths.

Ideally, conflict resolution is handled on FM level - checking for the necessary permissions beforehand, asking about overwriting/renaming files and merging folders. This also can make easier things like the FS layer doing these operations in a separate process.

One issue with this idea is that something being guaranteed at the time when the permission check was performed does not guarantee that this permission will be there at the time the file is actually written. These are edge cases, but they need to be handled gracefully. Example:

1. Start copy operation for File 1 and File 2, confirm permissions first
2. While File 1 is being written, the destination for File 2 gets taken up
3. There is now a conflict - should the new file be overwritten? *Can* it be overwritten?

Originally, the plan was to overwrite, but would that really be what the user would want? Who is supposed to win in this scenario: `cp file1 destination -f & cp file2 destination -f`?

One solution to this is to stub out all of the files that are to be copied, but this can create an incredible mess (imagine 10000 empty stub files in a directory if your computer crashed mid-copy).

So, for now the answer is to do both.

1. Stake out the copy, ask for permissions to overwrite there and then
2. Notify if conflicts occur during copy as well and ask for permissions 
3. Notify if fatal permission errors happen (but try to continue where possible)

```go
Copy(files map[string]string) (<-chan IOStatus, chan<- OPStatus, error)
Move(files map[string]string) (<-chan IOStatus, chan<- OPStatus, error)
//Copy(files []string, destination string) (<-chan IOStatus, chan<- OPStatus, error)
//Move(files []string, destination string) (<-chan IOStatus, chan<- OPStatus, error)

Trash(filenames []string) (<-chan IOStatus, chan<- OPStatus, error)  // Move to FS trash folder
Delete(filenames []string) (<-chan IOStatus, chan<- OPStatus, error) // Erase files for good

Mkdir(name string) error
```

	// File open/preview tools

	// Open and preview operations should also be done on FS level to some degree
	// For remote FS this'd allow fetching remote thumbnails (as opposed to whole file)
	// Or things like opening remote files by downloading to tmp and watching changes
	// Preview mechanisms are not defined yet, neither are mechanisms for opening files.
	// xdg-open is stupid and doesn't support multiple arguments.
	// xdg-mime can tell the defaults, so can handle this on FM level on Linux.

	// Some sort of functions would also need to exist to move files across filesystems.
	Open(filenames []string) //opens file in a relevant local app (by what mechanism?)
	// Can return a string of filenames specifically on the local FS to be opened by a FM-level mechanism.

	Preview(filename string) //returns some sort of preview object for FM use
	// Preview could in theory only accept images or raw text.
	// Up to FS to provide the actual previews, in this scenario. Can also be done out-of-process.
	// Might be nice to have a mechanism for getting multiple images, lower-quality images,
	// placeholders, and so on.

	// Cross-FS operation tools

	// For moving across filesystems, it might be interesting to use readers/writers.
	// Doing this outside of FM is complicated and may not work all that well with the out-of-process IO
	// that I would like to have at least for the local FS.
	// This is not impossible, but it requires the out-of-process components be implemented on FM level.
	// That requires dealing with IPC'ing things such as remote connection credentials.
	// This is not very fun.

	// However, the idea is that these will only be used to move data between filesystems.
	// On FM level, can define a path system that deals with filesystems, then wrappers for IO functions.
	// e.g. Mkdir("/home/user/newfolder") will call the local fs Mkdir(), while
	// Mkdir("cloud://newfolder") will call the cloud fs Mkdir()
	// The FM UI layer would not care about what functions to call, and would always just use the
	// generic Copy, Move, Open, Preview, etc. functions, which will then make the necessary calls.

	//Download(filename string) //returns some Reader
	//Upload(filename string)   //returns some Writer
	// These also need to return the relevant IOStatus and OPStatus channels to pause the operation.
	// up to FM to do conflict resolution, this should always overwrite and so on, only error in case
	// of permission denial and such.
}

// progress tracking
type IOStatus struct {
	CurrentFile  string            // get path of file currently worked on
	FileProgress int               // progress of this individual file %
	Progress     int               // total progress %
	Results      map[string]string // get paths of whatever files emerged as a result of completing the operation
	Status       OPStatus          // current status of the operation
	Error        error
}

// Knowing currently copied file allows more granular progress reporting and displaying it in the FM.
// Knowing files created as result of an operation allows for undoing it.

// For interacting with an ongoing operation
type OPStatus int

const (
	Ongoing OPStatus = iota
	Pause
	Cancel
	Fail
	Complete
)

// conflict resolution falls to the FM.


// if name == "" and contents == nil, this folder object is invalid (is this the go way? idk lol)

// The idea would be to have this exist as an interface so that other fun stuff like
// virtual file systems and network fs can be added

// so if any of these get called on the UI thread I'll get sad.



// For file permissions and per-FS settings, I could provide some simple building blocks
// that could allow file systems to provide simple UIs for managing those - I will need
// to have this exist in some form either way for handling things like authentication,
// for example. Cover a few basics - enough to flip some switches for the FS config and
// basic permission handling. Could also straight up allow web views for authentication
// and dealing with the complicated world of cloud sharing.

// Remember, this is all for a GUI-based file manager platform.
