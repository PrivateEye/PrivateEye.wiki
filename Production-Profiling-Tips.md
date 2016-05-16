Profiling in production is a hard learned skill. This document is meant to provide some tips and strategies to help you in becoming better at production profiling.

###The Trade Offs

Most of the skill in production profiling is understanding the trade off between the amount of information you are able to get versus the runtime cost of providing that information. The main goal of profiling in production is to be able to profile while the application is up and servicing requests. Turning on instrumentation will have a cost associated with it that can both reduce throughput and raise latency (often significantly).

If you are on a stereotypical web application that is IO bound and servicing only a few requests per second many of these tricks may not apply to you. The performance trade off of measuring information may not be large enough that you care. If however you are on a system with more load it may be very important to you. 

A commonly asked question is how much profiling costs. It depends greatly on what you are trying to measure!

PrivateEye offers many ways of filtering information at a very fine grained level that can be used to help limit the weight of our "touch" on the production application.

###Filter Everything

By default when you run PrivateEye in production it will turn off all tracking. Some things are normally very inexpensive to turn on, others are more expensive and you should be very careful with. In general, the order in terms of associated costs are:

MethodTracking
AllocationTracking
ExceptionTracking
GCTracking

Both ExceptionTracking and GCTracking can be enabled on most environments with low overhead. AllocationTracking is normally orders of magnitude heavier (without filters) and MethodTracking is likely one to two orders of magnitude above AllocationTracking. Remember when turning things on/off that it will do exactly as you said.

###Measure First

As with anything you should always measure in a controlled environment first to get a rough idea of how turning on certain settings may affect your production environment. Every production environment is different and every application has different needs. There is no way to know up front how things may affect your given scenario, much better to have experimented in a lab environment with simulated load than to have angry customers!

###Method Filtering

The tracking of method invocations is the heaviest metric to turn on as this requires two messages for every method call. Often the IO associated with tracking a call is far heavier than the call itself. A naive example of this can be seen in the difference between calling a getter and tracking that the getter was called.

The most common way of method filtering is through the use of soft filters. These filters, which can be set dynamically, control which information should be sent to the profiler. You can add and remove filters dynamically by using the addIncludeFilter/addExcludeFilter methods (these methods take regular expressions).

The order of operations is to check excludes first. If a method has not been excluded the includes are then checked. If there is at least one include the item will be required to pass one of the include filters in order to be sent. Simply turning on the default filters which filter out system libraries can often lead to a > 50% reduction in the numbers of messages being sent.

There are also hard filters in the CLR profiler. If you set a hard filter the performance will be better than setting a soft profiler, however it will not be able to be changed once the application is running. To reach optimum performance, prefer hard filters for things you doubt that you will have interest in (often things such as system libraries).

In the mono profiler, there is a hard filter 'nogettersetters', which will disable all tracking on getter and setter methods in an optimized way. Note that once you turn on this type of hard filter you cannot turn it off at runtime.

###Method Sampling

While filters can help change the number of overall methods to track, they cannot help you in the case that you have a method you would like to track but it is called very often. Imagine the case of a method I want to track that is being called 100,000 times/second. Tracking all 100,000 calls will be fairly heavy. In this case there is also the ability to dynamically sample invocations of the method.

You can use the samplems parameter to control the behaviour around this. What samplems does is to limit the number of samples based on frequency. In the example above we could set samplems to 50. This would say "I want to track calls to this method but randomly pick one call every 50ms to track". With 100,000 calls per second to the method this would pick randomly 20 of those calls to sample. It will also drastically lower the weight of profiling this method. 

It is important to note the difference between method sampling and stack snapshotting. Stack snapshotting gives you statistical information about the stack only. Method sampling simply does not track every single call, but when it does track a call it gives you perfect information about that call.

###Analyze Later

One common method to reduce the overhead on the production application is to not analyze the results live as they are occurring. Instead consider using StartRecording then later playback the session in a controlled way. Having the client process information coming from the profiler is obviously more costly than simply recording it. This helps keep buffers clear on both sides, avoiding any kind of blocking. Later you can replay the session in your REPL using Replay.

Replaying is also generally preferred with a production environment as it allows you to deterministically re-evaluate the same profiling session multiple times. This allows you to explore what was happening and start looking at different points in the time line in different ways. This is especially powerful when using Observables. In general the use of Observables in a heavy way (say doing IO) is not recommended when doing production profiling as they are run on the same thread that is handling the parsing of the feed (for performance reasons).

Even when running in record mode you can still adjust filtering on the fly. If you also want to be able to process while recording you can use `StartRecordingInteractive`, but remember that this incurs the cost of processing the messages which can put a heavier weight overall on the system.
