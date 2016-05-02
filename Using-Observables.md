
While the query model in memory allowing you to execute common queries against the profiling session is useful there will arise times where you want to see something that is not provided in the profiling session model. There are also many cases where you are interested in a series of things happening not just a flat model of what happened. For both of these reasons PrivateEye also provides a reactive model provided via observables.

To start let's connect an application to our REPL instance.

```code
> startListening();;
Starting TCP listening on TCP endpoint: 127.0.0.1:4444.
val it : unit = ()
> TCP connection accepted
Received identification Mono PrivateEye v0.4.0 Process Id 828 Commercial: False

```

Now that we have a process connected we can observe things that are happening in that process. In this case I am interested in garbage collections that are happening in the other process. I am not only interested in the % time in Garbage Collection (GC) as is shown by the windows tooling, I am interested in each actual GC and how long it is pausing the process (these numbers are surprisingly difficult to get!).

PrivateEye offers observables about GC including onGCStart, onGCEnd, and onGCCompleted. For this example GCCompleted is the one that we are interested in.

```code
> onGCCompleted() |> Observable.subscribe(fun x -> printf "GC occurred gen %d time %f\n" x.Generation x.TimeSpan.TotalMilliseconds);;
val it : System.IDisposable =
  Microsoft.FSharp.Core.CompilerServices.RuntimeHelpers+CreateEvent@790-1[System.EventHandler`1[PrivateEye.Bridge.profilersession.GCCompletedEventArgs],PrivateEye.Bridge.profilersession.GCCompletedEventArgs]
```

After setting up this observable we will now get realtime output as garbage collections occur in the process we are connected to. Note that using printf into your console for things that happen frequently is probably a bad idea as your console quickly becomes useless!

```code
GC occurred gen 0 time 11.463800
GC occurred gen 0 time 11.641800
GC occurred gen 1 time 23.242600
GC occurred gen 0 time 7.934000
GC occurred gen 0 time 8.073200
GC occurred gen 0 time 8.117400
GC occurred gen 0 time 9.856300
GC occurred gen 0 time 7.650100
GC occurred gen 0 time 13.252300
GC occurred gen 0 time 4.938100
```

Here we are just writing to the console but we could just as easily be updating an in memory model, taking a histogram, updating a dashboard, or even updating a live chart using the same technique. Note that when using record/replay you can replay multiple times, the observables will be called on every replay. This allows you to deterministically replay a given session many times while making changes to your observables.

There are many observables available in PrivateEye. Here is the full list, see the API guide for more information on the parameters that get passed on invocation.

### Method Call Instances

If you look below at MethodEnter/Leave/Completed and Allocation you will notice that all include a CallId. The CallId is a unique identifier that is associated to an instance of a method call. This can be very useful for correlating things back to a unique instance of a method call. 

## Observables

### onAllocation() 

Returns an observable for when an allocation occurs

#### Argument ObjectAllocatedEventArgs

Property | Description
------------ | -------------
Method|A MethodInformation pointing to the method
Type|A TypeInformation pointing to the type of the allocation
Time|The time of the allocation
Stack|An array of StackEntry representing the stack
CallId|The id of the instance of the call that made the allocation

### onException() 

Returns an observable for when an Exception occurs

#### Argument ExceptionThrownEventArgs

Property | Description
------------ | -------------
Method|A MethodInformation pointing to the method
Type|A TypeInformation pointing to the type of the allocation
Time|The time the exception was thrown

### onGCStart()

Returns an observable for when garbage collection starts

#### Argument GCEventArgs

Property | Description
------------ | -------------
Time|The time the GC started
Generation|The generation being collected

### onGCEnd()

Returns an observable for when garbage collection ends

#### Argument GCEventArgs

Property | Description
------------ | -------------
Time|The time the GC ended
Generation|The generation being collected


### onGCCompleted()

Returns an observable for when garbage collection ends tying it back to when it started (providing times). If there was no start this observable will not be raised.

#### Argument GCCompletedEventArgs

Property | Description
------------ | -------------
TimeStart|The time the GC started
TimeEnd|The time the GC ended
Generation|The generation being collected
TimeSpan|A TimeSpan representing the time in collection


### onMethodEnter()

Returns an observable for when a method is entered (affected by filtering)

#### Argument MethodEnterEventArgs

Property | Description
------------ | -------------
Caller|A MethodInformation of the calling method
Method|A MethodInnformation of the called method
Time|The time the call
CallId|A unique identifier representing this instance of the call


### onMethodLeave()

Returns an observable for when a method is left (affected by filtering)

#### Argument MethodLeaveEventArgs

Property | Description
------------ | -------------
Method|A MethodInnformation of the called method
Time|The time the call
CallId|A unique identifier representing this instance of the call

### onMethodCalled()

Returns an observable representing when a method is called. This observable is triggered on the leave of a method and includes the duration of the method call.


#### Argument MethodCalledEventArgs

Property | Description
------------ | -------------
Memthod|A MethodInnformation of the called method
Time|The time the call
TimeIn|The duration of the call
TimeSpan|A TimeSpan representing the duration of the call
CallId|A unique identifier representing this instance of the call
