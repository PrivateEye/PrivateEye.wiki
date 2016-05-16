###Installation

Download the installation package and unzip it locally. In the package there are two scripts (launchapp64.cmd and launchapp32.cmd). You can use either of these scripts to load the profiler with an executable.

Alternatively you can do yourself what these scripts do. In windows the setting of a profiler is handled through environment variables. The scripts simply set these environment variables for you.

```
set COR_ENABLE_PROFILING=1
set COR_PROFILER={D51126CE-1443-42ED-8FD6-B4D32C466292}
set COR_PROFILER_PATH=%~dp0x64\PrivateEye.Profiler.dll
set PRIVATEEYE_PROFILER_MODE=0
set PRIVATEEYE_PROFILER_PORT=4444
```

More info about environment variables is provided later.

Note there are two versions of the profiler (32bit vs 64bit). The environment variables that need to be set are slightly different, depending on the architecture. For 32 bit:

```
set COR_ENABLE_PROFILING=1
set COR_PROFILER={D51126CE-1443-42ED-8FD6-B4D32C466292}
set COR_PROFILER_PATH=%~dp0Win32\PrivateEye.Profiler.dll
set PRIVATEEYE_PROFILER_MODE=0
set PRIVATEEYE_PROFILER_PORT=4444
```

###Profiling a Windows Service
###Profiling an IIS Application
###Arguments



