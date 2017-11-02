Debugger functions

```c
void Dbg::AttachRVDbg()
```
This will hook a structured exception handler callback and set up crucial features for RVDbg

```c
int Dbg::AssignThread(HANDLE Thread)
```
Inserts a thread into the debugger's internal thread pool

```c
void Dbg::SetModule(BOOLEAN use, const char* OriginalModuleName, const char* ModuleCopyName)
```
Set whether the debugger will use a module for page exceptions

```c
void Dbg::SetPauseMode(BOOLEAN Pause)
```
Set the type of pausing the debugger will use.

*Constants* ***>***
 
* ***PAUSE_ALL*** "Suspend all threads"

* ***PAUSE_SINGLE*** "Suspend the thread the exception occurred in"

* ***PAUSE_CONTINUE*** "No suspended threads, immediate continuation" 