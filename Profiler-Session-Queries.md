
PrivateEye provides an in memory model that covers many of the most common queries developers want to use against a process. Queries such as which methods were called the most, which types have been allocated the most, or which methods call a given method (you can also always build your own by hooking into observables). In this document we will look at the helper query methods that are provided and how they may be used in a typical profiling session. 

First let's start listening and start up the application we wish to research in connect mode.

```code
> startListening();;
Starting TCP listening on TCP endpoint: 127.0.0.1:4444.
val it : unit = ()

```

```code
 /opt/mono/bin/mono --profile=peye bin/clusternode/EventStore.ClusterNode.exe 
```

```code
> TCP connection accepted
Received identification Mono PrivateEye v0.4.0 Process Id 1234 Commercial: False
```

The application is now connected to the profiler. I am interested in figuring out what allocations may be happening in the application.

```code
- mostAllocatedTypes();;
val it : seq<PrivateEye.Bridge.profilersession.TypeInformation> =
  seq
    [PrivateEye.Bridge.profilersession.TypeInformation;
     PrivateEye.Bridge.profilersession.TypeInformation;
     PrivateEye.Bridge.profilersession.TypeInformation;
     PrivateEye.Bridge.profilersession.TypeInformation; ...]
```

This is not very useful for an interactive session but it let's us know that the return value is a seq<TypeInformation>. Type information has the following properties associated with it.

Property | Description
------------ | -------------
Name|The name of the type
ThrownCount|How many times this type has been thrown
AllocatedCount|How many times this type has been allocated
AllocatedSize|Overall size of allocations


There are also two methods on TypeInformation GetAllocatedBy and GetEffectiveAllocatedBy. These return a Seq<MethodAllocationInformation> that represent the methods that have directly (AllocatedBy) or indirectly (EffectiveAllocatedBy) allocated this type. MethodAllocationInformation includes the following

Property | Description
------------ | -------------
Method|A link the to MethodInformation of the allocating method
AllocationCount|How many times this method allocated this type
AllocationSize|The size of the allocations of this type

If you are just using an interactive session though you may prefer just to use the custom pretty printers that come with PrivateEye. To do this just run addFsiPrinters(). Our return value is just a Seq so we can pipe it to other things as well.

```code
> addFsiPrinters();;
val it : unit = ()
> mostAllocatedTypes() |> Seq.take 5;;
val it : seq<PrivateEye.Bridge.profilersession.TypeInformation> =
  --------------------------------------------------------------------------------
|Name                                      |    Allocs|     Alloc Size|  Thrown|
--------------------------------------------------------------------------------
|System.Byte[]                             |     30313|        35.65MB|       0|
|System.String                             |     65438|         5.34MB|       0|
|System.Reflection.PropertyInfo[]          |     94142|         4.76MB|       0|
|System.Char[]                             |     13060|         4.68MB|       0|
|.Entry[]                                  |      2572|         2.94MB|       0|
--------------------------------------------------------------------------------
```

You can also see further information on the TypeInformation by looking at a single TypeInformation.

```code
> mostAllocatedTypes() |> Seq.take 6 |> Seq.last;;
val it : PrivateEye.Bridge.profilersession.TypeInformation =
  Name: NLog.Common.AsyncContinuation[]
Allocs:      72886		Size :          2.78MB
Thrown:          0		

Allocated By:
--------------------------------------------------------------------------------
|                1|System.Void NLog.Targets.Wrappers.AsyncTargetWrapper:.ctor (NLog.Targets.Target,int,NLog.Targets.Wrappers.AsyncTargetWrapperOverflowAction)|
|            72835|System.Void NLog.Targets.Wrappers.AsyncTargetWrapper:ProcessPendingEvents (object)|
|               50|System.Void NLog.Targets.FileTarget:Write (NLog.Common.AsyncLogEventInfo[])|
--------------------------------------------------------------------------------
Actual Allocations By
--------------------------------------------------------------------------------
|            72886|System.Object System.Object:__icall_wrapper_ves_icall_array_new_specific (intptr,int)|
--------------------------------------------------------------------------------

```

This shows us all the information including the effective/actual allocations by method.

There are other helper methods associated with TypeInformation

Method | Description
------------ | -------------
mostThrownTypes | Types ordered by thrown 
mostAllocatedTypes | Types ordered by allocation size

Another common question to look at is in method calls. Which methods have been called the most? Which methods allocated the most? Which methods are throwing exceptions? This information is also available. To start let's look at mostCalledMethods.

```code
- mostCalledMethods();;
val it : seq<PrivateEye.Bridge.profilersession.MethodInformation> =
  seq
    [PrivateEye.Bridge.profilersession.MethodInformation
       {AllocatedCount = 56UL;
        CalledFromCount = 1UL;
        CallsToCount = 1UL;};
     PrivateEye.Bridge.profilersession.MethodInformation
       {AllocatedCount = 3UL;
        CalledFromCount = 1UL;
        CallsToCount = 0UL;};
     PrivateEye.Bridge.profilersession.MethodInformation
       {AllocatedCount = 0UL;
        CalledFromCount = 1UL;
        CallsToCount = 0UL;};
     PrivateEye.Bridge.profilersession.MethodInformation
       {AllocatedCount = 1UL;
        CalledFromCount = 1UL;
        CallsToCount = 1UL;}; ...]
```

mostCalledMethods returns a seq<MethodInformation>. Method information contains information that the profiler has tracked about method calls including:

Property | Description
------------ | -------------
Name | The full name of the method
CalledCount | How many times this method has been called
ExceptionsThrown | How many exceptions this method has thrown
AllocationsMadeCount | How many allocations this method has made
AllocationsMadeSize | The size of allocations from this method
EffectiveAllocationsMadeCount | How many allocations this method or methods under it that are filtered have made
EffectiveAllocationsMadeSize | The size of allocations from this method or methods under it that are filtered
TotalTime | The total time in or below this method (nanoseconds)
TimeUnder | The total time this method spent in calls it made
AllocatedCount | The number of types this method has allocated
CallsToCount | The number of methods this method calls
CalledFromCount | The number of methods that call this method

There are also three method calls on MethodInformation GetAllocated, GetCallsTo, and GetCallsFrom. GetAllocated returns the types and counts of the objects this method has allocated.

GetCallsFrom and GetCalls to represent counts of where this method has been called from or calls to. Both return MethodCallInfo which contains the following:

Property | Description
------------ | -------------
Method | The MethodInformation of the method
Count | The number of times called to/from

Using the CalledFrom/CallsTo you basically have a full graph in memory of which methods call which methods and how many times these calls have occurred.

As with TypeInformation there are also custom printers for working interactively with MethodInformations that are also included with addFsiPrinter()

```code
> addFsiPrinters();;
val it : unit = ()
> mostCalledMethods() |> Seq.take 5;;
val it : seq<PrivateEye.Bridge.profilersession.MethodInformation> =
  
---------------------------------------------------------------------------------------------------------
|Name                             | Sampled| Total Time|  Allocs|    A. Size|  AAlloc|   AA. Size|Thrown|
---------------------------------------------------------------------------------------------------------
|BusQueueStatsCollector:Processing| 1336925|   716.4960|       0|    0 bytes|       0|    0 bytes|     0|
|QueueStatsCollector:ProcessingSta| 1336899|   687.7571|       0|    0 bytes|       0|    0 bytes|     0|
|BusQueueStatsCollector:Processing| 1299883|  1985.5031|       0|    0 bytes|       0|    0 bytes|     0|
|BusQueueStatsCollector:EnterIdle |  724879|  2067.9400|       0|    0 bytes|       0|    0 bytes|     0|
|BusQueueStatsCollector:EnterBusy |  713333|  3642.7504|       0|    0 bytes|       0|    0 bytes|     0|
---------------------------------------------------------------------------------------------------------
```

You can get more information by returning a single MethodInformation

```code
> mostCalledMethods() |> Seq.head;;
val it : PrivateEye.Bridge.profilersession.MethodInformation =
  Name: System.Void EventStore.Core.Bus.QueueStatsCollector:ProcessingEnded (int)
Samples  :    1445807		Tail   :               0
Allocs  :          0		Size   :         0 bytes
A.Allocs:          0		A.Size :         0 bytes
Time T  :  777534456		Under  :               0

Calls To:
--------------------------------------------------------------------------------
--------------------------------------------------------------------------------
Called From:
--------------------------------------------------------------------------------
|          1445760|System.Void EventStore.Core.Services.TimerService.ThreadBasedScheduler:DoTiming ()|
--------------------------------------------------------------------------------

```

There are many helper methods for retrieving information about methods, these are defined in privateeye.fsx

Method | Description
------------ | -------------
mostTimeMethods | Methods ordered by time spent in them
mostUnderMethods | Methods ordered by time spent in or under them
highestAfferent | Methods ordered by how many places they are called from
highestEfferent | Methods ordered by how many places they call to
mostCalledMethods | Methods ordered by how many times they are called
mostActualAllocatingMethods | Methods ordered by how many allocations they directly did
mostAllocatingMethods | Methods ordered by how many allocations they indirectly did
methodsThrowingExceptions | Methods ordered by how many exceptions they have thrown
