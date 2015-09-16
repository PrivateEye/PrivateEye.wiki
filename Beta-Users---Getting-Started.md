
***
##Getting Started##
###Linux or OSX using Mono###
#### Prerequisites ####
Have F# installed and in path.

###Installing the Profiler###
With your beta access, you should have received a download link to privateeye.0.1-beta.{os}. Once you have extracted this, you will find a setup script.

run `sudo ./package_install_profiler.sh`. This will install the profiler and give you the ability to specify the private eye profiler as part of executing a mono application.

e.g.
```
mono --profile=peye:debug,mode=connect,ip=localhost,port=4444 hello_world.exe
```

###Starting the Profiler within F# ###
Now that we've installed the profiler, let's test it all. The beta package ships with a sample application and source that you can use to test if everything is working.

Start the F# REPL and start listening
```
./package_start_fsi_and_listen.sh
```
This will start the F# REPL and inform the profiler to start listening.

Let's start the sample application in a separate session, 

```
./run_sample_app.sh
or
mono --profile=peye:debug,mode=connect,ip=localhost,port=4444 your_application.exe
```

this application will actually connect to the profiler in the F# REPL and you will see the following message appear in the REPL.

```
> TCP connection accepted
```
This means that everything has worked and you can now explore some of the methods exposed via the Private Eye F# helpers.

```
> most_called_methods() |> Seq.take 10;;
val it : seq<PrivateEye.Bridge.readmodel.MethodInformation> =

--------------------------------------------------------------------------------
|Name                             |  Called| Total Time|Allocs|  A. Size|Thrown|
--------------------------------------------------------------------------------
|__icall_wrapper_mono_object_new_s|      69|     1.5532|    69|     1448|     0|
|ForceFlushProfiler ()            |      63|    16.3457|     0|        0|     0|
|DE259A95ABCA4803A7731665B38DB33A |      63|     0.7386|     0|        0|     0|
|Sleep (int)                      |      61|177313.3167|     0|        0|     0|
|Sleep_internal (int)             |      61|177311.3501|     0|        0|     0|
|__icall_wrapper_mono_array_new_sp|      10|      0.058|    10|      771|     0|
|GetHashCode ()                   |       8|     0.0057|     0|        0|     0|
|GetHashCode (string)             |       8|     1.5488|     1|       26|     0|
|runtime_invoke_void (object,intpt|       6|   125.0193|     0|        0|     0|
|Add (string,bool)                |       5|   103.2067|     0|        0|     0|
--------------------------------------------------------------------------------
```