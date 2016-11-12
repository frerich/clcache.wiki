This page collects references to various caveats which were noticed during development of usage of clcache.

### No cache hits when building via Visual Studio IDE or [MSBuild](https://msdn.microsoft.com/en-us/library/dd293626.aspx)

Various people (see e.g. GitHub issues [#33](../../issues/33) or [#135](../../issues/135)) reported that they do not see any cache hits when running clcache via the [MSBuild](https://msdn.microsoft.com/en-us/library/dd293626.aspx) tool, which is the build tool executed by the Visual Studio IDE. The symptom is that a clean rebuild, or just cleaning, a project and then rebuilding does not cause any cache hits even though nothing changed.

The reason for this is that the [CL Task](https://msdn.microsoft.com/en-us/library/ee862477.aspx) used by MSBuild has a feature which makes it track all files written while executing a task, and when cleaning the project all those files are deleted. Alas, this also causes any cached files created by clcache to be tracked and hence deleted. The documentation explains:

> [..]
> **TLogFileWrites** - Optional ITaskItem[] parameter.
> Specifies an array of items that represent the write file tracking logs.
> A write-file tracking log (.tlog) contains the names of the output files that are written by a task, and is used by the project build system to support incremental builds. For more information, see the TrackerLogDirectory and TrackFileAccess parameters in this table.
> [..]
>
> **TrackFileAccess** - Optional Boolean parameter.
> If true, tracks file access patterns.
> For more information, see the TLogReadFiles and TLogWriteFiles parameters in this table.

To fix this, open the `.vcxproj` file of your project and extend (or add) the `Globals` property group such that the `TrackFileAccess` parameter is set to `false`:

```xml
<PropertyGroup Label="Globals">
    ...
    <TrackFileAccess>false</TrackFileAccess>
</PropertyGroup>
```

If you don't want to modify these properties in your `.vcxproj` file you pass them while invoking MSBuild directly. Other useful properties in combination with clcache are `/p:CLToolExe=clcache.exe /p:CLToolPath=c:\path\to\the\clcache`
```
msbuild.exe /p:TrackFileAccess=false /p:CLToolExe=clcache.exe /p:CLToolPath=c:\path\to\the\clcache
```


