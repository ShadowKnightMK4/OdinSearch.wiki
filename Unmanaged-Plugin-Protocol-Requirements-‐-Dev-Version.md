### Unmanaged Plugin Protocol Requirements - Dev Version

This write up assumes some C knowledge and working with Visual Studio.

1. Set your new project to Compile as a DLL (or Linux .SO) file.
2. Your project ***must*** export undecorated routines as for example "AllDone" instead of "AllDone_opidaksjkdas-0dsa". This means export as extern "C" if using a C/C++ compiler.
3. Your unmanaged plugin is expected to export these routines below - most from [the base C# communication class](https://github.com/ShadowKnightMK4/OdinSearch/wiki/OdinSearch_OutputConsumerBase)
4. List of exported routines follows.
* void AllDone()
* void Blocked(const wchar_t* Blocked)
* bool HasPendingActions()
* void Match(const wchar_t* fullpath_to_match)
* void Messaging(const wchar_t* Message)
* bool ResolvePendingActions() 
* bool SearchBegin(DWORD Start_as_Ticks)
* void WasNotMatched(const wchar_t* fullpath_to_notmatch)
* bool PluginInit(DWORD Version)
* void SetCustomArg(const wchar_t* name, LPVOID ArgValue)


Points to Consider:
* Your Match and WasNotMatched will be receiving Unicode strings instead of .NET FileSystemInfo items.
* PluginInit is called with the version of the protocol the software would be using. Your plugin should return true if it supports it. Dev protocol is set to 0 currently once released, the protocol number may be changed. Once released, the protocol is considered frozen as is.
*  SetCustomArg is not implemented yet on the managed side for unmanaged plugins but you *should* export it still so your plugin can receive custom arg info values when that feature is added.
*  Your Unmanaged Plugin is functionally placed in the .NET ecosystem system with a wrapper class.

The two additional Routines PluginInit(DWORD Version) and SetCustomArg() work like this.

On loading your Plugin, the app will call PluginInit() and pass the int representing the version of the protocol it uses. If your plugin supports it, return true otherwise return false.  The SetCustomArg currently is not called as of version 0.  It is there to eventually define a way to support assigning custom argument values to external plugins. It's still expected to be exported.











