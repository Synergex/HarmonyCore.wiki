![Harmony Core Logo](/images/logo.png)

# File Specifications at Runtime

> TODO: Needs improving and code samples.

This document describes the procedure for providing code that will be used to determine data file specs at runtime.

The basic process is to write a class that:

* Inherits from Harmony.Core.FileIO.FileChannelManager
* Overrides the OpenChannel method
* Provides a custom value for fileName
* Calls parent.OpenChannel

An example can be found in Harmony.Core.FileIO.HookableFileChannelManager which provides support for adding I/O Hooks classes in a Harmony Core environment.

If you need custom file specs AND I/O hooks then you should inherit from Harmony.Core.FileIO.HookableFileChannelManager and follow the same procedure described above.

Having created the custom class you will need to make it available through dependency injection by adding code in the Startup.ConfigureServicesCustom() partial method.
