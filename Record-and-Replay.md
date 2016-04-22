
PrivateEye supports the ability to record and replay sessions. This can be quite valuable as it allows you to record a profiling session then deterministically replay the same session repeatedly looking at it in different ways. In this document we will go through an example recording/replaying process.

```code
> startListening();;
Starting TCP listening on TCP endpoint: 127.0.0.1:4444.
val it : unit = ()
> startRecording("mysession.foo");;
val it : unit = ()
```

When recording, recording must be started *before* the connection is made for the session. This is due to a partial session not being replayable. If you already have a connection you must disconnect it before you can record.

There are two ways of recording. startRecording will just record the session. startRecodingInteractive will record and also process the information while recording. If you for instance just run startRecording() you will not be able to while the recording is running execute queries such as mostCalledMethods. If you want to also issue queries while recording then use startRecordingInteractive(). You can still issue commands such as changing filters in either mode. 

The simple recording is also much faster than running in any form of interactive mode. If you want to lighten your touch in profiling something in production taking a recording then analyzing it offline after is often a good strategy.

Now let's start our thing to record:

```code
/opt/mono/bin/mono --profile=peye bin/clusternode/EventStore.ClusterNode.exe
```

Our REPL will show

```code
> TCP connection accepted
> mostCalledMethods();;
val it : seq<PrivateEye.Bridge.profilersession.MethodInformation> =
  
---------------------------------------------------------------------------------------------------------
|Name                             | Sampled| Total Time|  Allocs|    A. Size|  AAlloc|   AA. Size|Thrown|
---------------------------------------------------------------------------------------------------------
---------------------------------------------------------------------------------------------------------
```

*Note that since startRecording() was run there is no data in our session.*

**Warning: Recording can make very large files. Even only a minute or two of information can easily be in the 10s of GB of data.**

After recording we can see that the file was created

```code
>ls -al
drwxrwxr-x  2 greg greg       4096 Apr 22 14:22 .
drwxrwxr-x 17 greg greg       4096 Mar 16 20:59 ..
-rw-rw-r--  1 greg greg   58720256 Apr 22 14:35 mysession.foo

```

Now we will go back and analyze the session that we recorded.

```code
> replayRecording("mysession.foo");;
Starting replay.
Received identification Mono PrivateEye v0.4.0 Process Id 484 Commercial: False
Replay status 5898240/58720256 10.0%
val it : System.Threading.Tasks.Task =
  System.Threading.Tasks.Task {AsyncState = null;
                               CreationOptions = None;
                               Exception = null;
                               Id = 1;
                               IsCanceled = false;
                               IsCompleted = false;
                               IsFaulted = false;
                               Status = Running;}
> Replay status 11796480/58720256 20.1%
Replay status 17694720/58720256 30.1%
Replay status 23592960/58720256 40.2%
Replay status 29491200/58720256 50.2%
Replay status 35389440/58720256 60.3%
Replay status 41287680/58720256 70.3%
Replay status 47185920/58720256 80.4%
Replay status 53084160/58720256 90.4%
Replay completed.
- 
```

Now that the session has been replayed you can access your query model as normal. As example

```code
> mostCalledMethods() |> Seq.take 5;; 
val it : seq<PrivateEye.Bridge.profilersession.MethodInformation> =
  
---------------------------------------------------------------------------------------------------------
|Name                             | Sampled| Total Time|  Allocs|    A. Size|  AAlloc|   AA. Size|Thrown|
---------------------------------------------------------------------------------------------------------
|ScanProperties (System.Collection|   57853| 21289.1389|  100402|     6.53MB|       1|   48 bytes|     0|
|GetAllReadableProperties (System.|   52408|   545.8512|   99106|     5.00MB|       0|    0 bytes|     0|
|op_GreaterThanOrEqual (NLog.LogLe|   52159|    17.3421|       0|    0 bytes|       0|    0 bytes|     0|
|get_IsTraceEnabled ()            |   52095|    51.5701|       2|   76 bytes|       2|   76 bytes|     0|
|QueueStatsCollector:ProcessingSta|   42769|    19.1528|       0|    0 bytes|       0|    0 bytes|     0|
---------------------------------------------------------------------------------------------------------
```

At any time you can also replay the session a second time if you want.

```code
> resetSession();;
val it : unit = ()
> replayRecording("mysession.foo");;  
Starting replay.
Received identification Mono PrivateEye v0.4.0 Process Id 484 Commercial: False
val it : System.Threading.Tasks.Task =
  System.Threading.Tasks.Task {AsyncState = null;
                               CreationOptions = None;
                               Exception = null;
                               Id = 2;
                               IsCanceled = false;
                               IsCompleted = false;
                               IsFaulted = false;
                               Status = Running;}
> Replay status 5898240/58720256 10.0%
Replay status 11796480/58720256 20.1%
Replay status 17694720/58720256 30.1%
Replay status 23592960/58720256 40.2%
Replay status 29491200/58720256 50.2%
Replay status 35389440/58720256 60.3%
Replay status 41287680/58720256 70.3%
Replay status 47185920/58720256 80.4%
Replay status 53084160/58720256 90.4%
Replay completed.

- mostCalledMethods() |> Seq.take 5;;
val it : seq<PrivateEye.Bridge.profilersession.MethodInformation> =
  
---------------------------------------------------------------------------------------------------------
|Name                             | Sampled| Total Time|  Allocs|    A. Size|  AAlloc|   AA. Size|Thrown|
---------------------------------------------------------------------------------------------------------
|ScanProperties (System.Collection|   57853| 21289.1389|  100402|     6.53MB|       1|   48 bytes|     0|
|GetAllReadableProperties (System.|   52408|   545.8512|   99106|     5.00MB|       0|    0 bytes|     0|
|op_GreaterThanOrEqual (NLog.LogLe|   52159|    17.3421|       0|    0 bytes|       0|    0 bytes|     0|
|get_IsTraceEnabled ()            |   52095|    51.5701|       2|   76 bytes|       2|   76 bytes|     0|
|QueueStatsCollector:ProcessingSta|   42769|    19.1528|       0|    0 bytes|       0|    0 bytes|     0|
---------------------------------------------------------------------------------------------------------
```

The ability to replay a session on the fly is much more interesting when you combine it with Observables. When replaying a session the observables will be called the same as if they were running connected to a live app. This gives you the ability to add observables/replay/change observables/replay and continue replaying the session until you find the information that you are interested in.