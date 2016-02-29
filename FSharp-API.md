# Private Eye F# API

While checking out privateeye.fsx is the easiest way to see what varying methods are doing, this document enumerates the methods and explains what each does.

## Utility Methods

This section covers the utility methods in PrivateEye such as connecting to a remote profiler or getting the status on the profiler.

### addFsiPrinters()

Adds custom fsi printers into the fsi session. Without adding custom printers you will get the default behaviour of fsi for printing returned results.

Before
```
- mostCalledMethods();;
val it : seq<profilersession.MethodInformation> =
  seq
    [PrivateEye.Bridge.profilersession.MethodInformation;
     PrivateEye.Bridge.profilersession.MethodInformation;
     PrivateEye.Bridge.profilersession.MethodInformation;
     PrivateEye.Bridge.profilersession.MethodInformation; ...]
```

After
```
> mostCalledMethods();;
val it : seq<profilersession.MethodInformation> =

--------------------------------------------------------------------------------
|Name                             |  Called| Total Time|Allocs|  A. Size|Thrown|
--------------------------------------------------------------------------------
|ProcessBlock (byte[],int)        | 3176533| 16402.0126|     0|        0|     0|
|get_Chars (int)                  |  170507|   483.9711|     0|        0|     0|
|get_Rank ()                      |  140403|  2138.1667|     0|        0|     0|
|GetRank (System.Array)           |  140403|   915.1704|     0|        0|     0|
|get_Length ()                    |  131869|  2944.0053|     0|        0|     0|
|__icall_wrapper_mono_object_new_s|   81548|   922.2145| 81548|  3493132|     0|
|CachePropertyInfo (System.Reflect|   78383|   302.0055|     0|        0|     0|
|ReadSegment (byte[],int,int)     |   76117|   416.0591|     0|        0|     0|
|GetAttributeFlagsImpl ()         |   73713|   874.5466|     0|        0|     0|
|GetAttributes (System.RuntimeType|   73713|   291.3721|     0|        0|     0|
--------------------------------------------------------------------------------
```

### connectTo(endPoint : IPEndPoint)

Connects to a listening profiler located at endPoint. You should see the TCP connection be accepted after.

### startListenning()

Begins listening on the default IP/Port (127.0.0.1:4444) for incoming connections from a profiler.

### startListenningOn(endPoint : IPEndPoint)

Begins listening on the IP/Port provided in the endpoint for incoming connections.

### profilerStats()

Returns statistics on the profiler including how many messages and of what type have been processed.

### getFilters()

Returns the effective filters for the profiler you are connected to.

## Control Methods

### addIncludeFilter(x : string) 

Adds an include filter dynamically to the connected profiler instance. The string supports regexps

### removeIncludeFilter(x : string) 

Removes an include filter dynamically to the connected profiler instance. The string supports regexps

### addExcludeFilter(x : string) 

Adds an exclude filter dynamically to the connected profiler instance. The string supports regexps 

### removeExcludeFilter(x : string) 

Removes an exclude filter dynamically to the connected profiler instance. The string supports regexps

### enableGCTracking() 

Enables the tracking of garbage collection events on the connected profiler instance. OnGCStarted/Ended/Completed need this enabled to operate.

### disableGCTracking() 

Disables the tracking of garbage collections events on the connected profiler instance

### enableAllocationTracking() 

Enables the tracking of allocations on the connected profiler instance. onAllocation() as well as the aggregated information about method allocations need this to work.

### disableAllocationTracking() 

Enables the tracking of allocations on the connected profiler instance.

### enableMethodTracking() 

Enables the tracking of fine grained method events on the connected profiler instance. onMethodCalled() and the data abbout method calls need this enabled in order to work.

### disableMethodTracking()

Enables the tracking of fine grained method events on the connected profiler instance

### enableExceptionTracking()

Enables the tracking of Exception events on the connected profiler instance

### disableExceptionTracking()

Disables the tracking of Exception events on the connected profiler instance.


## Queries

###mostCalledMethods() : seq<MethodInformation>

Returns methods sorted by how many times they have been called.

###mostAllocatingMethods() : seq<MethodInformation>

Returns methods sorted by how many allocations have been done effectively in that method (eg with filtering applied).

###mostActualAllocatingMethods() : seq<MethodInformation>

Returns methods sorted by how many actual allocations have been done (eg without filtering applied).



## Observables

### onAllocation()

Returns an observable for when an allocation occurs

### onException() 

Returns an observable for when an Exception occurs

### onGCStart()

Returns an observable for when garbage collection starts

### onGCEnd()

Returns an observable for when garbage collection ends

### onGCCompleted()

Returns an observable for when garbage collection ends tying it back to when it started (providing times). If there was no start this observable will not be raised.

### onMethodEnter()

Returns an observable for when a method is entered (affected by filtering)

### onMethodLeave()

Returns an observable for when a method is left (affected by filtering)



### onMethodCalled()

Returns an observable representing when a method is called. This observable is triggered on the leave of a method and includes the duration of the method call.