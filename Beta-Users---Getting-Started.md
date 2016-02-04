
**Getting started**

To start with run fsi (or any fsharp interactive instance, sublime etc) with the following command line. 

```
fsi.exe --load:privateeye.fsx
```

in your interactive environment then type:

```
> open PrivateEye.Bridge;;
> Profiler.StartListening();;
Starting TCP listening on TCP endpoint: 127.0.0.1:4444.
Segments count: 1, buffers count: 16, should be when full: 16
val it : unit = ()
```

Your profiler is now up and listening. Now you can run the application that you would like to profile. In this case I will use a ready made example due to its simplicity; EventStore.

`mono --profile=peye:mode=connect,startenabled bin/clusternode/EventStore.ClusterNode.exe`

Note in this case I am using mono. Running the windows profiler is slightly different but instructions are included in the release documents. Also note the startenabled command line option, this will start the profiler with all messages turned on. If you do not include this you can also selectively turn on different message types using enableAllocationTracking() etc.

Now we can try to get some information out of the system.

```
- mostCalledMethods();;
val it : seq<profilersession.MethodInformation> =
  seq
    [PrivateEye.Bridge.profilersession.MethodInformation;
     PrivateEye.Bridge.profilersession.MethodInformation;
     PrivateEye.Bridge.profilersession.MethodInformation;
     PrivateEye.Bridge.profilersession.MethodInformation; ...]
```
Let's me know that we have a sequence of MethodInformation. This is not however that useful to interact with. To make it more useful let's try adding some default printers.

```
addFsiPrinters();;
val it : unit = ()
```

Now let's try mostCalledMethods again. OUCH that was a lot of data. Of course what is being returned from mostCalledMethods is just a Seq so we can further play with it.

```
> mostCalledMethods() |> Seq.take 10;;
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

We can see which are the most called methods. Of course we could also pipe this to Seq.filter, to a chart, or to a CSV file if we wanted. Try running it again: the numbers update in real time.

To see all the information available on a MethodInformation let's try looking at just one.

```
> mostTimeMethods() |> Seq.head;;
val it : profilersession.MethodInformation =
  Name: System.Void NLog.Internal.ObjectGraphScanner:ScanProperties (System.Collections.Generic.List`1<T>,object,int,System.Collections.Generic.Dictionary`2<object, int>)
Calls :      13291		Tail :               0
Allocs:          0		Size :               0
Time T: 123835438105		Under:    122167508159

Calls To:
--------------------------------------------------------------------------------
|           368413|System.Boolean System.RuntimeType:IsDefined (System.Type,bool)|
--------------------------------------------------------------------------------
Called From:
--------------------------------------------------------------------------------
|            13301|T[] NLog.Internal.ObjectGraphScanner:FindReachableObjects (object[])|
--------------------------------------------------------------------------------
```

As you can see here you can see the number of times it was called. The number of tail calls made. The number of allocations and the total size of the allocations. Time in and Time Under are the time spent in this method vs the time spent under this method (methods it calls).

Under this you can see what methods this method has called and how many times. You can also see where this method is called from and how many times. Note that with all the MethodInformations this represents the entire runtime call graph.

You can also get information about types.

```
> mostAllocatedTypes() |> Seq.take 10;;
val it : seq<profilersession.TypeInformation> =
  --------------------------------------------------------------------------------
|Name                                      |    Allocs|     Alloc Size|  Thrown|
--------------------------------------------------------------------------------
|System.String                             |     20412|        1453556|       0|
|System.Reflection.PropertyInfo[]          |     23340|        1239976|       0|
|System.Int32[]                            |      8159|         844212|       0|
|EventStore.Core.TransactionLog.Chunks.TFCh|         1|         800032|       0|
|System.Byte[]                             |       626|         784323|       0|
|.Entry[]                                  |       729|         744984|       0|
|System.Object[]                           |      7579|         641336|       0|
|.InternalEnumerator`1                     |     12536|         401152|       0|
|.<>__AnonType5`2                          |     11082|         354624|       0|
|System.Text.RegularExpressions.RegexNode  |      4425|         283200|       0|
--------------------------------------------------------------------------------
```

Another method you may be interested in mostThrownTypes here. Note these represent any throw. We can also look at a single one of these to see more information on individual items. Let's avoid String as that one is probably huge! :)

```
> mostAllocatedTypes() |> Seq.take 5 |> Seq.last;;
val it : profilersession.TypeInformation =
  Name: System.Byte[]
Allocs:        626		Size :          784323
Thrown:          0

Allocated By:
--------------------------------------------------------------------------------
|              600|System.Object System.Object:__icall_wrapper_mono_array_new_specific (intptr,int)|
|                2|System.Void System.Reflection.Assembly:FillName (System.Reflection.Assembly,System.Reflection.AssemblyName)|
|                1|System.Boolean System.ConsoleDriver:TtySetup (string,string,byte[]&,int*&)|
|               23|System.Void System.Threading.ThreadPool:pool_queue (System.Runtime.Remoting.Messaging.AsyncResult)|
--------------------------------------------------------------------------------
```

Here we can see that byte[] has been allocated 626 times for about 784kb of space. We can also see where each of those allocations happened. Note that we are currently running with no excludes so often we see things internal to the runtime itself.


Of course there are some other more interesting things that you can do. I will show this command but I highly recommend you don't run it if you care about your instance of fsi.

```
onAllocation() |> Observable.subscribe(fun x -> printfn "Alloc %s" x.Method.Name)
```

Did you run it? Sorry about that. But PrivateEye also supports real time observables of most things happening in the process you are profiling. This can allow for doing some pretty cool stuff with real time updating charts / looking for patterns etc.

Now the last thing to do is to exit your hopefully still working fsi and edit private.fsx. I know the printing we saw above is cool but its not really the point. The point is its only a few hundred lines of code that act as a template for how you can do anything yourself! We are getting ready to put up a contrib repository and we hope to see lots of privateeye.fsxs say one with fscharts, another with deedle, maybe even a cool real time dashboard. The data is all there; you are a hacker; hack.