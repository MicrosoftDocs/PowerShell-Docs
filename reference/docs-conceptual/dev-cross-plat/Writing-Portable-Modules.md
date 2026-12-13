---
description: This article explains how to create new modules or update existing modules so that they work across the platforms supported by PowerShell.
ms.date: 12/13/2026
title: Writing Portable Modules
---

# Portable Modules

Windows PowerShell is written for [.NET Framework][03], while PowerShell 7+ (and PowerShell Core 6)
is written for [.NET][04]. Portable modules are modules that work in both Windows PowerShell 5.1 and
PowerShell 7+. While .NET Framework and .NET share a large common API surface (captured by .NET
Standard 2.0), there are differences in available APIs between the two runtimes and between Windows
PowerShell and PowerShell 7+. Modules intended to be used in both environments need to account for
these differences.

## Porting an existing module

### Porting a PSSnapIn

PowerShell [SnapIns][07] aren't supported in PowerShell Core. However, it's trivial to convert a
PSSnapIn to a PowerShell module. Typically, the PSSnapIn registration code is in a single source
file of a class that derives from [PSSnapIn][14]. Remove this source file from the build; it's no
longer needed.

Use [New-ModuleManifest][13] to create a new module manifest that replaces the need for the PSSnapIn
registration code. Some values from the **PSSnapIn** (such as **Description**) can be reused within
the module manifest.

The **RootModule** property in the module manifest should be set to the name of the assembly
(`.dll`) implementing the cmdlets.

### Analyzing .NET API compatibility

To port existing binary modules written for Windows PowerShell 5.1 to work with PowerShell 7+, evaluate
which .NET Framework APIs your module depends on:

- Use the [.NET Upgrade Assistant][08] to analyze .NET Framework libraries and identify APIs that
  aren't supported on modern .NET.
- Enable the [.NET platform compatibility analyzer (`CA1416`)][16] to catch OS-specific API calls at
  compile time when targeting cross-platform or multi-targeted builds.
- Add [runtime checks][15] (`OperatingSystem` or `RuntimeInformation`) to guard capabilities that are
  only available on specific operating systems or .NET runtimes.

## Creating a new module

To create a new portable binary module from the command line, use the [.NET SDK][02]. You can
either scaffold a project using the PowerShell Standard module template shown below, or follow the
step-by-step walkthrough in [How to create a Standard Library binary module][17] using
`dotnet new classlib`. For guidance on selecting the right NuGet packages and setting
`PrivateAssets="all"`, see [Choosing the right PowerShell NuGet package][18].

### Installing the PowerShell Standard module template

Once the .NET SDK (7.0 or later for `dotnet new install`) is installed, install the template
package to generate a portable PowerShell module project targeting `netstandard2.0`. The generated
module is compatible with Windows PowerShell 5.1, PowerShell 7+, Windows, Linux, and macOS.

The following example shows how to install the template:

```powershell
dotnet new install Microsoft.PowerShell.Standard.Module.Template
```

```output
The following template packages will be installed:
   Microsoft.PowerShell.Standard.Module.Template

Success: Microsoft.PowerShell.Standard.Module.Template::0.1.3 installed the following templates:
Template Name               Short Name  Language  Tags
--------------------------  ----------  --------  -------------------------
PowerShell Standard Module  psmodule    [C#]      Library/PowerShell/Module
```

### Creating a new module project

After the template is installed, you can create a new PowerShell module project using that template.
In this example, the sample module is called 'myModule'.

```
PS> mkdir myModule

    Directory: C:\Users\Steve

Mode LastWriteTime Length Name
---- ------------- ------ ----
d----- 8/3/2018 2:41 PM myModule

PS> cd myModule
PS C:\Users\Steve\myModule> dotnet new psmodule
The template "PowerShell Standard Module" was created successfully.

Processing post-creation actions...
Restoring  C:\Users\Steve\myModule\myModule.csproj:
  Determining projects to restore...
  Restored C:\Users\Steve\myModule\myModule.csproj (in 184 ms).
Restore succeeded.
```

### Building the module

Use standard .NET CLI commands to build the project.

```powershell
dotnet build
```

```output
PS C:\Users\Steve\myModule> dotnet build
MSBuild version 17.6.3+07e294721 for .NET
  Determining projects to restore...
  All projects are up-to-date for restore.
  PowerShellPG -> C:\Users\Steve\myModule\bin\Debug\netstandard2.0\myModule.dll

Build succeeded.
    0 Warning(s)
    0 Error(s)

Time Elapsed 00:00:02.36
```

### Testing the module

After building the module, you can import it and execute the sample cmdlet.

```powershell
Import-Module .\bin\Debug\netstandard2.0\myModule.dll
Test-SampleCmdlet -?
Test-SampleCmdlet -FavoriteNumber 7 -FavoritePet Cat
```

```output
NAME
    Test-SampleCmdlet

SYNTAX
    Test-SampleCmdlet [-FavoriteNumber] <int> [[-FavoritePet] {Cat | Dog | Horse}] [<CommonParameters>]


ALIASES
    None


REMARKS
    None


FavoriteNumber FavoritePet
-------------- -----------
             7 Cat
```

### Debugging the module

For a guide on setting up Visual Studio Code to debug the module, see
[Using Visual Studio Code for debugging compiled cmdlets][12].

## Supporting technologies

The following sections describe in detail some of the technologies used by this template.

### .NET Standard Library

[.NET Standard][05] is a formal specification of .NET APIs that are available in all .NET
implementations. Managed code targeting .NET Standard works with the .NET Framework and .NET Core
versions that are compatible with that version of the .NET Standard.

> [!NOTE]
> Although an API may exist in .NET Standard, the API implementation in .NET Core may throw a
> `PlatformNotSupportedException` at runtime, so to verify compatibility with Windows PowerShell
> and PowerShell Core, the best practice is to run tests for your module within both environments.
> Also run tests on Linux and macOS if your module is intended to be cross-platform.

Targeting .NET Standard helps ensure that, as the module evolves, incompatible APIs don't
accidentally get introduced into the module. Incompatibilities are discovered at compile time
instead of runtime.

However, it isn't required to target .NET Standard for a module to work with both Windows PowerShell
and PowerShell Core, as long as you use compatible APIs. The Intermediate Language (IL) is
compatible between the two runtimes. You can target .NET Framework 4.6.1, which is compatible with
.NET Standard 2.0. If you don't use APIs outside of .NET Standard 2.0, then your module works with
PowerShell Core 6 without recompilation.

### PowerShell Standard Library

The [PowerShell Standard][09] library is a formal specification of PowerShell APIs available in all
PowerShell versions greater than or equal to the version of that standard.

For example, [PowerShell Standard 5.1][10] is compatible with both Windows PowerShell 5.1 and
PowerShell Core 6.0 or newer.

We recommend you compile your module using PowerShell Standard Library. The library ensures the APIs
are available and implemented in both Windows PowerShell and PowerShell Core 6. PowerShell Standard
is intended to always be forwards-compatible. A module built using PowerShell Standard Library 5.1
will always be compatible with future versions of PowerShell.

### Module Manifest

#### Indicating Compatibility With Windows PowerShell and PowerShell Core

After validating that your module works with both Windows PowerShell and PowerShell Core, the module
manifest should explicitly indicate compatibility by using the [CompatiblePSEditions][06] property.
A value of `Desktop` means that the module is compatible with Windows PowerShell, while a value of
`Core` means that the module is compatible with PowerShell Core. Including both `Desktop` and `Core`
means that the module is compatible with both Windows PowerShell and PowerShell Core.

> [!NOTE]
> `Core` doesn't automatically mean that the module is compatible with Windows, Linux, and macOS.
> The **CompatiblePSEditions** property was introduced in PowerShell v5. Module manifests that use
> the **CompatiblePSEditions** property fail to load in versions prior to PowerShell v5.

### Indicating OS Compatibility

First, validate that your module works on Linux and macOS. Next, indicate compatibility with those
operating systems in the module manifest. This makes it easier for users to find your module for
their operating system when published to the [PowerShell Gallery][11].

Within the module manifest, the `PrivateData` property has a `PSData` sub-property. The optional
`Tags` property of `PSData` takes an array of values that show up in PowerShell Gallery. The
PowerShell Gallery supports the following compatibility values:

| Tag               | Description                                |
|-------------------|--------------------------------------------|
| PSEdition_Core    | Compatible with PowerShell 7+ (and Core 6) |
| PSEdition_Desktop | Compatible with Windows PowerShell         |
| Windows           | Compatible with Windows                    |
| Linux             | Compatible with Linux (no specific distro) |
| macOS             | Compatible with macOS                      |

Example:

```powershell
@{
    GUID = "4ae9fd46-338a-459c-8186-07f910774cb8"
    Author = "Microsoft Corporation"
    CompanyName = "Microsoft Corporation"
    Copyright = "(C) Microsoft Corporation. All rights reserved."
    HelpInfoUri = "https://go.microsoft.com/fwlink/?linkid=855962"
    ModuleVersion = "1.2.4"
    PowerShellVersion = "3.0"
    ClrVersion = "4.0"
    RootModule = "PackageManagement.psm1"
    Description = 'PackageManagement (a.k.a. OneGet) is a new way to discover and install software packages from around the web.
 it's a manager or multiplexer of existing package managers (also called package providers) that unifies Windows package management with a single Windows PowerShell interface. With PackageManagement, you can do the following.
  - Manage a list of software repositories in which packages can be searched, acquired and installed
  - Discover software packages
  - Seamlessly install, uninstall, and inventory packages from one or more software repositories'

    CmdletsToExport = @(
        'Find-Package',
        'Get-Package',
        'Get-PackageProvider',
        'Get-PackageSource',
        'Install-Package',
        'Import-PackageProvider'
        'Find-PackageProvider'
        'Install-PackageProvider'
        'Register-PackageSource',
        'Set-PackageSource',
        'Unregister-PackageSource',
        'Uninstall-Package'
        'Save-Package'
    )

    FormatsToProcess  = @('PackageManagement.format.ps1xml')

    PrivateData = @{
        PSData = @{
            Tags = @('PackageManagement', 'PSEdition_Core', 'PSEdition_Desktop', 'Windows', 'Linux', 'macOS')
            ProjectUri = 'https://oneget.org'
        }
    }
}
```

### Dependency on Native Libraries

Modules intended for use across different operating systems or processor architectures may depend on
a managed library that itself depends on some native libraries.

Prior to PowerShell 7, one would have to have custom code to load the appropriate native dll so that
the managed library can find it correctly.

With PowerShell 7, native binaries to load are searched in sub-folders within the managed library's
location following a subset of the [.NET RID Catalog][01] notation.

```
managed.dll folder
    |
    |--- 'win-x64' folder
    |       |--- native.dll
    |
    |--- 'win-x86' folder
    |       |--- native.dll
    |
    |--- 'win-arm' folder
    |       |--- native.dll
    |
    |--- 'win-arm64' folder
    |       |--- native.dll
    |
    |--- 'linux-x64' folder
    |       |--- native.so
    |
    |--- 'linux-x86' folder
    |       |--- native.so
    |
    |--- 'linux-arm' folder
    |       |--- native.so
    |
    |--- 'linux-arm64' folder
    |       |--- native.so
    |
    |--- 'osx-x64' folder
    |       |--- native.dylib
```

<!-- link references -->
[01]: /dotnet/core/rid-catalog
[02]: /dotnet/core/tools/
[03]: /dotnet/framework/
[04]: /dotnet/fundamentals/
[05]: /dotnet/standard/net-standard
[06]: /powershell/gallery/concepts/module-psedition-support
[07]: /powershell/scripting/developer/cmdlet/modules-and-snap-ins
[08]: /dotnet/core/porting/upgrade-assistant-overview
[09]: https://github.com/PowerShell/PowerShellStandard
[10]: https://www.nuget.org/packages/PowerShellStandard.Library/5.1.0
[11]: https://www.powershellgallery.com
[12]: vscode/using-vscode-for-debugging-compiled-cmdlets.md
[13]: xref:Microsoft.PowerShell.Core.New-ModuleManifest
[14]: xref:System.Management.Automation.PSSnapIn
[15]: xref:System.Runtime.InteropServices.RuntimeInformation.FrameworkDescription%2A
[16]: /dotnet/standard/analyzers/platform-compat-analyzer
[17]: create-standard-library-binary-Module.md
[18]: choosing-the-right-nuget-package.md
