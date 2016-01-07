###Overview

PrivateEye is a code based profiling system. It is currently primarily run within a F# REPL though it can be used in any .NET environment (as an example you can use it from within LinqPad or directly from C# code). Internally the code that you interact with is just a C# library (with F# wrappers around it). 

*Example Session*
```
> mostCalledMethods() |> Seq.take 5;;
val it : seq<profilersession.MethodInformation> =

---------------------------------------------------------------------------------------------------------
|Name                             | Sampled| Total Time|  Allocs|    A. Size|  AAlloc|   AA. Size|Thrown|
---------------------------------------------------------------------------------------------------------
|get_Chars (int)                  | 2185584|  3050.5493|       0|    0 bytes|       0|    0 bytes|     0|
|ToIndex (int)                    |  667673|   795.8825|       0|    0 bytes|       0|    0 bytes|     0|
|AppendBufferPrimitive (byte,byte[|  423256|   586.8371|       0|    0 bytes|       0|    0 bytes|     0|
|__icall_wrapper_mono_object_new_s|  254786|   895.9915|  254786|    15.38MB|  254786|    15.38MB|     0|
|GetUnicodeCategory (char)        |  224037|   436.0236|       0|    0 bytes|       0|    0 bytes|     0|
---------------------------------------------------------------------------------------------------------
> mostAllocatedTypes() |> Seq.take 5;;
val it : seq<profilersession.TypeInformation> =
  --------------------------------------------------------------------------------
|Name                                      |    Allocs|     Alloc Size|  Thrown|
--------------------------------------------------------------------------------
|System.Byte[]                             |     87342|        15.84MB|       0|
|System.Char[]                             |      5849|         9.69MB|       0|
|System.String                             |     66354|         8.47MB|       0|
|.NodeData                                 |     11877|         1.63MB|       0|
|System.Xml.XmlText                        |     37342|         1.42MB|       0|
--------------------------------------------------------------------------------
> mostAllocatedTypes() |> Seq.head;;
val it : profilersession.TypeInformation =
  Name: System.Byte[]
Allocs:      87342		Size :         15.84MB
Thrown:          0

Allocated By:
--------------------------------------------------------------------------------
|            86235|System.Object System.Object:__icall_wrapper_mono_array_new_specific (intptr,int)|
|               14|System.Void System.Reflection.Assembly:FillName (System.Reflection.Assembly,System.Reflection.AssemblyName)|
|                1|System.Boolean System.ConsoleDriver:TtySetup (string,string,byte[]&,int*&)|
|                1|System.Net.SocketAddress System.Net.Sockets.Socket:LocalEndPoint_internal (intptr,int,int&)|
|             1084|System.Net.SocketAddress System.Net.Sockets.Socket:RemoteEndPoint_internal (intptr,int,int&)|
|                7|System.Object System.Object:__icall_wrapper_mono_remoting_wrapper (intptr,intptr)|
--------------------------------------------------------------------------------
```

###What is the Vision Behind PrivateEye

Although PrivateEye comes with some very useful command line helpers for the F# REPL accessed by calling addFsiPrinters() that produce output such as :

```
> mostCalledMethods() |> Seq.take 20;;
val it : seq<profilersession.MethodInformation> =

---------------------------------------------------------------------------------------------------------
|Name                             | Sampled| Total Time|  Allocs|    A. Size|  AAlloc|   AA. Size|Thrown|
---------------------------------------------------------------------------------------------------------
|get_Chars (int)                  | 2185584|  3050.5493|       0|    0 bytes|       0|    0 bytes|     0|
|ToIndex (int)                    |  667673|   795.8825|       0|    0 bytes|       0|    0 bytes|     0|
|AppendBufferPrimitive (byte,byte[|  423256|   586.8371|       0|    0 bytes|       0|    0 bytes|     0|
|__icall_wrapper_mono_object_new_s|  254786|   895.9915|  254786|    15.38MB|  254786|    15.38MB|     0|
|GetUnicodeCategory (char)        |  224037|   436.0236|       0|    0 bytes|       0|    0 bytes|     0|
|GetContraction (string,int,int,Mo|  221832|   800.5545|       0|    0 bytes|       0|    0 bytes|     0|
|IsIgnorable (int,byte)           |  217642|  1092.4001|       0|    0 bytes|       0|    0 bytes|     0|
|Equals (string,string)           |  175533|   217.6048|       0|    0 bytes|       0|    0 bytes|     0|
|op_Equality (string,string)      |  152360|   669.0930|       0|    0 bytes|       0|    0 bytes|     0|
|__icall_wrapper_mono_array_new_sp|  126306|   512.5844|  126306|    30.90MB|  126306|    30.90MB|     0|
|CharCopy (char*,char*,int)       |  119564|   394.5094|       0|    0 bytes|       0|    0 bytes|     0|
|GetExtenderType (int)            |  116731|    80.6166|       0|    0 bytes|       0|    0 bytes|     0|
|Category (int)                   |  115148|   532.9602|       0|    0 bytes|       0|    0 bytes|     0|
|Category (int)                   |  115148|   618.9604|       0|    0 bytes|       0|    0 bytes|     0|
|IsIgnorable (int,System.Globaliza|  111828|   932.2478|       0|    0 bytes|       0|    0 bytes|     0|
|FilterOptions (int,System.Globali|  111643|   918.3057|       0|    0 bytes|       0|    0 bytes|     0|
|Level1 (int)                     |  111631|   337.2727|       0|    0 bytes|       0|    0 bytes|     0|
|Level3 (int)                     |  111631|   346.1018|       0|    0 bytes|       0|    0 bytes|     0|
|Level1 (int)                     |  111631|   527.9499|       0|    0 bytes|       0|    0 bytes|     0|
|Level2 (int)                     |  111621|   255.4537|       0|    0 bytes|       0|    0 bytes|     0|
---------------------------------------------------------------------------------------------------------
```

It is important to remember that this is not the core of what PrivateEye is all about. Without adding the pretty printers, this command would just come back as a seq&lt;MethodInformation&gt;. This sequence can be passed to any F# code that you can imagine and this code can do anything with the data. Consider as an example piping this information off the fsCharts and building some charts with the information. You are a hacker, go hack.

The PrivateEye repository on github is intended to be a place where custom .fsx on top of PrivateEye can be shared. As example if I built a series of nice charts on top I could submit my .fsx here in order to share it with other users. The possibilities of what can be done are astounding, especially with the observables that are exposed!


###Modes of Operation

PrivateEye currently supports two distinct modes of operation. The first where the profiler connects to the REPL is primarily based around the use case of a developer profiling code in a development environment. The second, where the profiler listens is focused at a production profiling use case.

####Developer Profiling
PrivateEye is a full featured profiler for profiling code in development. All of the behaviours you would typically expect from a profiler are supported 

* Method Call Tracking
* Method Call Timing
* Call Graph
* Allocation Analysis
* Dynamic Filtering
* Exception Tracking
* Fine Grained GC Tracking

All of this is exposed through a code based interface of a standard in memory model or very observables within the .NET/F# API.

####Production Profiling
PrivateEye is also a production profiling system. Have you ever had a production issue that would only show up intermittently and only in production? This is the use case we are aiming for. In this mode PrivateEye will lay dormant (doing only small amounts of work) until someone connects to the production instance to start profiling the production instance. At the time of writing the cost for most applications to have the profiler running is < 5%.

Once an issue is occuring or there is a deep question on the runtime a developer can connect to the production instance and start turning on selectively functionality they are interested in at a fine grained level. As an example if too much garbage collection is happening on the server you could turn on allocation monitoring which will start sending fine grained information about all the allocations happening in the runtime.

Perhaps there is something that is running slowly, a common case here might be Repository.Save that talks to a database. You can change filters to only enable this one mthod for tracking then pipe the observable to hdrHistogram to get a histogram for this method, all with minimum affect on the production environment or needing to add explicit measurments and redeploying to production.

Another mode of operation is to do samples as opposed to tracking everything. And example of this would be to set samplems to 100ms, what this means is that if a method gets called 100,000 times/second at most 1 sample/100ms will be taken. This is extremely useful when profiling production systems as it fits well in the tradeoff between amount of information vs affect on the production system you are profiling.
