# .NET 10 Upgrade

The ATLAS client (`11.6.1.100-W50`) is now updated to .NET 10.

!!! note "SQL Race API"

    The SQL Race API remains on .NET 8. This page covers the ATLAS client and the Display API only.
    For SQL Race, see [.NET 8 Upgrade](./net8-upgrade.md).

Users will need to consider upgrading any custom ATLAS plugins they have written to this framework.

The ATLAS installer includes the .NET 10 Desktop and ASP.NET Core runtimes that ATLAS needs.

## Existing plugins

Plugins built for .NET 8 are expected to remain compatible with ATLAS, but this is not something we can
guarantee. If a plugin uses .NET libraries that are no longer supported in .NET 10 you may find it necessary
to recompile it against .NET 10. We recommend upgrading to .NET 10 for performance and support.

## Display API

Version `11.6.1.100-W50` of the `Atlas.DisplayAPI` package is the first release to support .NET 10.

To upgrade a display plugin:

* Change the target framework in the project file from `net8.0-windows` to `net10.0-windows`
* Update the `Atlas.DisplayAPI` package reference to a version that supports .NET 10
* Update any other package references that are tied to the .NET version, for example `System.ComponentModel.Composition`
* Rebuild and test the plugin against the new ATLAS release

```xml
<PropertyGroup>
  <TargetFramework>net10.0-windows</TargetFramework>
</PropertyGroup>
```

The updated example plugins are available in the
[Display API examples repository](https://github.com/mat-docs/Atlas.DisplayAPI.Examples).

!!! hint

    If a project sets `GenerateAssemblyInfo` to `false`, the SDK no longer adds the Windows platform attribute
    implied by the `net10.0-windows` target framework. Add `[assembly: SupportedOSPlatform("windows")]` so the
    platform compatibility analyzer (CA1416) knows the library is Windows-only.

## C\#

You may wish to determine any initial portability concerns using the [Platform Compatibility Analyzer](https://docs.microsoft.com/en-us/dotnet/standard/analyzers/platform-compat-analyzer) and [.NET Portability Analyzer](https://docs.microsoft.com/en-us/dotnet/standard/analyzers/portability-analyzer). For C# there is also the [.NET Upgrade Assistant](https://docs.microsoft.com/en-us/dotnet/core/porting/upgrade-assistant-overview).

There might be instances when certain dependencies have to be updated or replaced, for example if they are no longer
supported in .NET 10.

### Porting Guides

[https://learn.microsoft.com/en-us/dotnet/core/porting/](https://learn.microsoft.com/en-us/dotnet/core/porting/)

[https://learn.microsoft.com/en-us/dotnet/desktop/wpf/migration/](https://learn.microsoft.com/en-us/dotnet/desktop/wpf/migration/)

[https://learn.microsoft.com/en-us/dotnet/standard/library-guidance/cross-platform-targeting](https://learn.microsoft.com/en-us/dotnet/standard/library-guidance/cross-platform-targeting)
