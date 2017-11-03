Debugger functions

```c
void Dbg::AttachRVDbg()
```
This will hook a structured exception handler callback and set up crucial features for RVDbg

***
***
```c
int Dbg::AssignThread(HANDLE Thread)
```
Inserts a thread into the debugger's internal thread pool

***
***
```c
void Dbg::SetModule(BOOLEAN use, const char* OriginalModuleName, const char* ModuleCopyName)
```
Set whether the debugger will use a module for page exceptions

***
***
```c
void Dbg::SetPauseMode(BOOLEAN Pause)
```
Set the type of pausing the debugger will use.

*Constants* ***>***
 
* ***PAUSE_ALL*** "Suspend all threads"

* ***PAUSE_SINGLE*** "Suspend the thread the exception occurred in"

* ***PAUSE_CONTINUE*** "No suspended threads, immediate continuation" 

***
***
```c
void Dbg::SetExceptionMode(BOOLEAN lExceptionMode)
```

Sets the exception mode, meaning that breakpoints will have the configurations set by the specified mode.

*Constants* ***>***
 
* ***IMMEDIATE_EXCEPTION*** "Exceptions that modify a specified virtual address and break at that location"

* ***PAGE_EXCEPTION*** "Exceptions that modify the memory region page protections and cause an access violation and compare the exception address to the breakpoint address"

* ***ACCESS_EXCEPTION*** "Modify the memory region page protections causing an access violation and compare if the data being accessed at the page is the data we specified in the breakpoint" 

