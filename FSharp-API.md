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

### profilerStats()

Returns statistics on the profiler including how many messages and of what type have been processed.

## Control Methods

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

### onMethodEnter()

Returns an observable for when a method is entered (affected by filtering)

### onMethodLeave()

Returns an observable for when a method is left (affected by filtering)



### onMethodCalled()

Returns an observable representing when a method is called. This observable is triggered on the leave of a method and includes the duration of the method call.

