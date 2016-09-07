# General

The crash_analysis module was based on Winappdbg before. However, I had some issues regarding hangs and decided to change it to use an external module (_BugId_)

## Structural Overview
Basically all work is performed by BugId, which is a wrapper to the _cdb.exe_ binary (Debugging Tools for Windows)
This is nice because of its stability, the downside is the need of having the _Debugging Tools for Windows_ installed, of course.

It is minor price to pay anyway.

## Dependencies

[Debugging Tools for Windows][cdb]

Use the third listed option: install the _Windows SDK_ and select only the _Debugging Tools for Windows_


[cdb]:https://msdn.microsoft.com/en-us/library/windows/hardware/ff551063(v=vs.85).aspx
