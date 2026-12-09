# Frequently Asked Questions

### How did you make this?

The program is written in Python, and uses the Resolve API to communicate with Davinci Resolve.

The user interface is implemented using `UIManager`, which is Resolve's built-in UI... uh... manager.  `UIManager` is not well documented and takes a good amount of trial and error to learn, but I like it because the end result is a native GUI interface running inside of Resolve.

### Why does this require Resolve Studio 21.2?

Blackmagic restricts scripty-type things to its paid studio versions of Resolve.  So that's the "Studio" part.  The "21.2" part is because of a heavy reliance on `Folder.GetParentFolder()` to build media pool paths, which is an API call introduced in 21.2.

### Why no Linux version? Do you hate freedom?

Blackmagic restricts Workflow Integration plugins to Windows and macOS.  If this stipulation is every lifted, I imagine Media Pool Navigator will work just fine on Linux.

### Did you use AI for any of this?

No.  I learned everything and wrote everything and that used to be completely normal.

### Is Media Pool Navigator ticklish?

No.