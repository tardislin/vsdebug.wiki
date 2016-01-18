
http://www.cnblogs.com/zhangchenliang/archive/2013/05/02/3054445.html   

### Introduction   
debugging is a process of finding out defects in the program and fixing them.
When you have some defects in your code, first of all you need to identify the root cause of the defect, which is called the debugging

All the important features of VS IDE for debugging like Breakpoint, labeling and saving breakpoints, putting conditions and filter on breakpoints, DataTips, Watch windows, Multithreaded debugging, Thread window, overview of parallel debugging and overview of IntelliTrace Debugging. I hope this will be very helpful for beginners to start up with and for becoming an expert on debugging. Please note, targeted Visual Studio version is Visual Studio 2010. Many things are common in older versions, but many features such as Labeling breakpoint, Pinned DataTip, Multithreaded Debugging, Parallel debugging and IntelliTrace are added in VS 2010.

### How to Start?   
Start Debugging: Debug Menu--select "Start Debugging" or press [F5]
If you have placed breakpoints in your code, then execution will begin automatically.
http://www.codeproject.com/KB/cs/MasteringInDebugging/debug1.png   

Another way to start the debugging by "Attach Process". 
Attach process will start a debug session for the application. Very much familiar with the attach process debugging for ASP.NET Web Application.  
[Debug Your ASP.NET Application that Hosted on IIS](http://www.cnblogs.com/zhangchenliang/archive/2013/05/02/3054445.html)   
[Remote IIS Debugging: Debug your ASP.NET Application which is hosted on "Remote IIS Server"](http://www.codeproject.com/Articles/38132/Remote-IIS-Debugging-Debug-your-ASP-NET-Applicatio)

### Breakpoints    
* Debugging with Breakpoints   clicking on the side bar of code or pressing [F9]  
  * Step Over/ [F10] 单步执行 execute the code line by line    
  * Step Into/ [F11] 单步进入 debugger will go inside the method   
  * Step Out/ [Shift-F11] 单步跳出 the execution will complete the execution of the method and will pause at the next statement from where it called    
  * Continue/ [F5] continue the program flow unless it reaches the next breakpoint     
  * Set Next Statement go to the particular line, Right click on the line and select "Set Next Statement" / Ctrl + Shift + F10  change the path of execution 
  * Show Next Statement [Ctrl+*]  marked as yellow    
* Labeling in Break Point    

* Conditional Breakpoint    
* Import / Export Breakpoint    
* Breakpoint Hit Count    
* Breakpoint When Hit    
* Breakpoint Filter   

Data Tip    
* Pin Inspect Value During Debugging    
* Drag-Drop Pin Data Tip    
* Adding Comments    
* Last Session Debugging Value    
* Import Export Data Tips    
* Change Value Using Data Tips    
* Clear Data Tips    

Watch Windows     
* Locals   
* Autos    
* Watch     
  * Creating Object ID    

Immediate Window    

Call Stack    

Debugging Multithreaded Program     
* Exploring Threads Window    
* Flag Just My Code    
* Break Point Filter - Multithread Debugging    

Debugging Parallel Program     
* Parallel Task and Parallel Stacks    

Debugging with IntelliTrace     
* Overview    
* Mapping with IntelliTrace    
* Filter IntelliTrace Data    

Useful Shortcut Keys For VS Debugging   

Further Study    

Summary
