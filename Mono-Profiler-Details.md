##Mono Bridge Guide

This document will look at the specifics of running the mono bridge including options that can be passed to the profiler. This document will not discuss overall interactions with the profiler, for that see the overview document and the F# api reference.

###Installation on OSX/Ubuntu

To install the profiler you can run

```
sudo ./package_install_profiler.sh
```

This script will copy the profiler binary to /usr/local/lib. You can also copy the profiler directly to your MONO_HOME/lib folder.

If you are having issues with the profiler not being found you can set MONO_LOG_LEVEL=debug and mono will print information on load showing where it is attempting to load the profiler from.

###Running the profiler

Unlike the windows profiler the mono profiler is much easier to configure/run, there are no special modes required for things like windows services or IIS installs. To run the profiler you simply need to place it on the mono command line.

```
mono --profile=peye whatever.exe
```

###Command Arguments

There are many command line arguments for the profiler to change how it works and there are many ways you can trade off a bit of information for more a faster execution. All of the arguments for the profiler are just passed across the command line of the form:

```
--profile=peye:arg1=value,arg2=value
```

There are examples of some common usages after.

####General

Argument | Description
------------ | -------------
help | Shows a listing of the available arguments
debug |Enables debug information
no cache | By default the profiler will cache for a short period of time before sending thigns, this disables caching
nogettersetter | Getters and setters are often of little value when profiling. This disables the tracking of them in an optimized way.
nodefaultfilter | By default the profiler will exclude System/Mono this option disables this filter
samplems=[NUM] | Enables only one sample per ms period of a method. As example if set to 10 ms and a method is called 5000 times in that 10ms period only one sample will be sent.
exclude=[Ex/Ex/Ex] | Things to exclude from profiling (note / separator) Mono would exclude everything that starts with Mono
include=[In/In/In] | Things to include in profiling   (note / separator) Mono would exclude everything that starts with Mono
what | Return the effective settings and exit

####Communications

Argument | Description
------------ | -------------
mode=[MODE] | Whether the profiler should listen or connect MODE=connect,listen default is connect
ip=[IP] | IP to connect to / listen on
port=[NUM] | Port to connect to / listen on

####Enabling at startup

Argument | Description
------------ | -------------
startenabled | Marks all tracking to be on from start Default (false)
allocenabled | Marks alloc tracking to be on from start
gcenabled | Marks gc tracking to be on from start
mtenabled | Marks method tracking to be on from start
allocenabled | Marks exception tracking to be on from start
	
####Debug

Argument | Description
------------ | -------------
debugenterleave | Debugs method enter/leave
debugallocs | Debugs allocations


###Examples

*Run profiler and figure out what the effective config is*

```
mono --profile=peye:mode=connect,ip=127.0.0.1,port=4444,whatif hello.exe
```

*Run profiler in connect mode to default end point*

```
mono --profile=peye:mode=connect,ip=127.0.0.1,port=4444 hello.exe
```

*Run profiler in listen mode*

```
mono --profile=peye:mode=listen,ip=192.168.0.22,port=4444 hello.exe
```

*Run profiler in listen mode with sampling limited to 100ms*

```
mono --profile=peye:mode=listen,ip=192.168.0.22,port=4444,samplems=100 hello.exe
```

*Run profiler in connect mode initially enabling all tracking to be done*

```
mono --profile=peye:mode=connect,ip=127.0.0.1,port=4444,startenabled hello.exe
```

*Run profiler in connect mode profiling everything*

```
mono --profile=peye:mode=connect,ip=127.0.0.1,port=4444,nodefaultfilter hello.exe
```

*Run profiler in connect mode profiling everything*

```
mono --profile=peye:mode=connect,ip=127.0.0.1,port=4444,nodefaultfilter hello.exe
```

*Run profiler in listen mode profiling only my code*

```
mono --profile=peye:mode=connect,ip=127.0.0.1,port=4444,include=MyCompany.MyProject hello.exe
```