### Managed Plugin Protocol Requirements ‐ Dev Version

This is an in progress document and features may change.


The internal loader class that loads youri plugin 'AssemblyLoading_Net7' - in the source file OdinSearch_OutputConsumer_ExternUnmangedPlugin.cs  makes a few assumptions. If these assumptions aren't valid, problems may occure.

#1 Loader class object and the plugin have the same .NET platform. 
#2 DateTime, string and FileSystemInfo are identical between each platform.
#3 The class you want to be used in the external plugin needs to be tagged a special way.

*Way to tag classes to be marked for use for the managed plugin system*
* Be tagged with an attribute that's currently called "OdinFileSearch_comsclass" - the implementation matters not.
* It must match the public exports of [the base C# communication class](https://github.com/ShadowKnightMK4/OdinSearch/wiki/OdinSearch_OutputConsumerBase) and the easiest way to do this is literally just copy the base class into a new file and start editing as needed. Don't forget to tag it.
* Currently the plugin wrapper code accepts custom args just fine, HOWEVER, the loader _does not actually_ send them to in the external plugin. Your plugin won't actually see them.
* The internal class has some groundwork to support loading multiple classed but the public Api handler, OdinSearch_OutputConsumer_ExternManaged - does not currently.
* Currently, your plugin is stored within the same namespace as the executing code - OdinSearch class library or the console front end. 