## Quick Start Instructions


#### Pre-requisites  
An [F#](http://fsharp.org/ "Fsharp") interactive editor (e.g. fsi or fsharpi) [1](#notes)  
Download and extract the [PrivateEye](http://www.privateeye.io/ "http://www.privateeye.io/") package for your O/S  
  
Open the following shell (command) sessions in the extracted folder.

----------

### Windows	

* In the first session, start F# and load the .fsx profiler  :mag:  
`runfsi.cmd`    [2](#notes)  

        ...
        > open PrivateEye.Bridge;;  
        > addFsiPrinters();;  
        > Profiler.StartListening();;  

* In the second session, run the sample hello_world application  :runner:  
`launchapp_anycpu hello_world.exe`
			

### Apple or Linux

* In the first session, install the Profiler  :mag:  
`sudo ./package_install_profiler.sh`  
   Start F# and listen  
`./package_start_fsi_and_listen.sh`  

* In the second session, run the sample application  :runner:  
`./run_sample_app.sh`  


----------

### See some Profiler results

In the the interactive profiler session you should now see "Tcp Connection Accepted" [...]  

View some results  

    > mostCalledMethods() |> Seq.take 2;;

When you've finished you can quit the profiler  
`#quit;;`  

----------  
### Notes

<a id="notes" href="#">^</a>

1. If using the F# REPL in Sublime, load the profiler:  
`#load "privateeye.fsx"`  
2. You may need to edit path details in runfsi.cmd and other scripts, e.g. 
`"%ProgramFiles(x86)%\Microsoft SDKs\F#\4.0\Framework\v4.0\FsiAnyCPU.exe" --load:privateeye.fsx`  
