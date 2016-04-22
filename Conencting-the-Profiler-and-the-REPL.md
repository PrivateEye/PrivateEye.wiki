PrivateEye supports two modes of connection between the profiler and the back end code. Before going into them its important to note that the two methods are largely focused on two separate use cases.

The first method is to have the profiler connect to the back end that is in listening mode. This is primarily focused on the use case of a developer profiling code on their workstation. If the back end is already in listening mode the profiler will profile everything that happens, this allows for a full profile even of an application that runs only for a few hundred ms and exits.

The second method is to have the profiler in listen mode and to have the back end connect to it. This mechanism is primarily focused on profiling code that is running in production. The profiler will come up in listen mode and at a later point a developer may connect to it to see what is happening at that point in time on a production server.

##Connect Mode

In connect mode the profiler will connect to the back end. The back end may or may not be listening yet when the application is started. To avoid losing information start listening in the back end first. As example:

```code
> startListening();;
Starting TCP listening on TCP endpoint: 127.0.0.1:4444.
val it : unit = ()
```

Then run your application that you want to profile

```code
/opt/mono/bin/mono --profile=peye bin/clusternode/EventStore.ClusterNode.exe
```

In your REPL you will see that the connection has been made.

```code
> TCP connection accepted
Received identification Mono PrivateEye v0.4.0 Process Id 3005 Commercial: False
```

You can also specify custom ports/addresses to both the back end and the profiler itself. For profilers see the options section of the Profiler Details document for the profiler you are using as the varying profilers have different ways of expressing options.

For the back end there is a method startListeningOn(IPEndPoint) that you can use to tell the back end to listen on a given interface/port. You would then connect the profiler to this custom address

```code
/opt/mono/bin/mono --profile=peye:mode=connect,ip=192.168.1.14,pport=1234 bin/clusternode/EventStore.ClusterNode.exe
```

You can also run the profiler on one machine and have it connect to another machine.

##Listen Mode

In listen mode the profiler will listen for incoming connections from the back end. The main use case for this mechanism is to bring up the profiler in "silent" mode in production at a low cost. Later if a problem begins happening in production you can on demand connect a REPL to the production system and dynamically turn on and off features of the profiler to diagnose the issue.

*Note that listen mode is only available in the commercial version.*

For the profiler please see the Profiler Details document for the profiler you are using as the varying profilers have different ways of specifying arguments.

To connect to a profiler that is running in listen mode from the back end you use the connectTo(IPEndPoint) method.

```code
/opt/mono/bin/mono --profile=peye:mode=listen bin/clusternode/EventStore.ClusterNode.exe
```

Later you can then connect to the profiler

```code
> open System.Net;;  
> connectTo(new IPEndPoint(IPAddress.Loopback, 4444));;
Connecting to: 127.0.0.1:4444
Connected.
Received identification Mono PrivateEye v0.4.0 Process Id 3519 Commercial: True
val it : unit = ()
```

*Note that in listen mode you have to turn on features of the profiler dynamically using methods such as enableAllocationTracking this is to limit the amount of overhead on a production system when connecting*