---
description: Creating an InitialSessionState
ms.date: 12/13/2026
title: Creating an InitialSessionState
---
# Creating an InitialSessionState

PowerShell commands run in a runspace.
To host PowerShell in your application, you must create a [System.Management.Automation.Runspaces.Runspace](/dotnet/api/System.Management.Automation.Runspaces.Runspace) object.
Every runspace has a [System.Management.Automation.Runspaces.InitialSessionState](/dotnet/api/System.Management.Automation.Runspaces.InitialSessionState) object associated with it.
The InitialSessionState specifies characteristics of the runspace, such as which commands, variables, and modules are available for that runspace.

## Create a default InitialSessionState

The [CreateDefault](/dotnet/api/System.Management.Automation.Runspaces.InitialSessionState.CreateDefault) and [CreateDefault2](/dotnet/api/System.Management.Automation.Runspaces.InitialSessionState.CreateDefault2) methods of the **InitialSessionState** class can be used to create an **InitialSessionState** object.
The **CreateDefault** method creates an **InitialSessionState** with all of the built-in commands loaded, while the **CreateDefault2** method loads only the commands required to host PowerShell (the commands from the Microsoft.PowerShell.Core module).

If you want to further limit the commands available in your host application you need to create a constrained runspace.
For information, see [Creating a constrained runspace](creating-a-constrained-runspace.md).

The following code shows how to create an **InitialSessionState**, assign it to a runspace, add commands to the pipeline in that runspace, and invoke the commands.
For more information about adding and invoking commands, see [Adding and invoking commands](adding-and-invoking-commands.md).

```csharp
namespace SampleHost
{
  using System;
  using System.Management.Automation;
  using System.Management.Automation.Runspaces;

  class HostP4b
  {
    static void Main(string[] args)
    {
      // Call InitialSessionState.CreateDefault() to create an empty
      // InitialSessionState object, then add the variables that will be
      // available when the runspace is opened.
      InitialSessionState iss = InitialSessionState.CreateDefault();
      SessionStateVariableEntry var1 =
        new SessionStateVariableEntry("test1",
                                      "MyVar1",
                                      "Initial session state MyVar1 test");
      iss.Variables.Add(var1);

      SessionStateVariableEntry var2 =
        new SessionStateVariableEntry("test2",
                                      "MyVar2",
                                      "Initial session state MyVar2 test");
      iss.Variables.Add(var2);

      // Call RunspaceFactory.CreateRunspace(InitialSessionState) to
      // create the runspace where the pipeline is run.
      Runspace rs = RunspaceFactory.CreateRunspace(iss);
      rs.Open();

      // Call PowerShell.Create() to create the PowerShell object, then
      // specify the runspace and pipeline commands.
      PowerShell ps = PowerShell.Create();
      ps.Runspace = rs;
      ps.AddCommand("Get-Variable");
      ps.AddArgument("test*");

      Console.WriteLine("Variable             Value");
      Console.WriteLine("--------------------------");

      // Call ps.Invoke() to run the pipeline synchronously.
      foreach (PSObject result in ps.Invoke())
      {
        Console.WriteLine("{0,-20}{1}",
            result.Members["Name"].Value,
            result.Members["Value"].Value);
      } // End foreach.

      // Close the runspace to free resources.
      rs.Close();

    } // End Main.
  } // End SampleHost.
}
```

## Configuring and bundling modules in PowerShell SDK hosts

When hosting PowerShell with the `Microsoft.PowerShell.SDK` NuGet package, PowerShell resolves
`$PSHOME` to the directory containing `System.Management.Automation.dll`. By default, the hosted
runspace's `$env:PSModulePath` searches `$PSHOME/Modules` (and standard user/shared PowerShell
module directories) rather than Windows PowerShell 5.1 system directories such as
`C:\Windows\System32\WindowsPowerShell\v1.0\Modules`.

Keep the following behavior in mind when configuring modules in a hosted SDK application:

- **Default module availability:** `InitialSessionState.CreateDefault2()` loads only the core
  commands from `Microsoft.PowerShell.Core`. Commands from other built-in modules (such as
  `Microsoft.PowerShell.Management` or `Microsoft.PowerShell.Utility`) are auto-loaded on demand if
  the corresponding module folders exist in `$env:PSModulePath`—including `$PSHOME/Modules`—or can
  be preloaded with `ImportPSModule()`. `InitialSessionState.CreateDefault()` adds the broader set
  of built-in cmdlets and providers directly to the initial session state.
- **Preloading specific or bundled modules:** Use
  [ImportPSModule](/dotnet/api/system.management.automation.runspaces.initialsessionstate.importpsmodule)
  to load modules by name from `$env:PSModulePath` (or by full path to a `.psd1`/`.psm1` file), or
  use
  [ImportPSModulesFromPath](/dotnet/api/system.management.automation.runspaces.initialsessionstate.importpsmodulesfrompath)
  to load all modules packaged in a custom directory distributed with your application.
- **Execution policy on Windows:** If your hosted application imports script modules (`.psm1`) or
  module manifests (`.psd1`) on Windows, set `InitialSessionState.ExecutionPolicy` appropriately
  (for example, `Microsoft.PowerShell.ExecutionPolicy.RemoteSigned` or `Bypass`), because the
  Windows default policy (`Restricted`) blocks script module loading when running outside an
  explicitly configured session.

The following example configures a custom runspace with `CreateDefault2()`, sets the execution policy,
imports a built-in SDK module by name, and loads custom modules bundled alongside the application:

```csharp
using System;
using System.IO;
using System.Management.Automation;
using System.Management.Automation.Runspaces;
using Microsoft.PowerShell;

InitialSessionState iss = InitialSessionState.CreateDefault2();

// On Windows, allow loading bundled script modules.
if (OperatingSystem.IsWindows())
{
    iss.ExecutionPolicy = ExecutionPolicy.RemoteSigned;
}

// Preload built-in modules (resolved via $env:PSModulePath / $PSHOME/Modules).
iss.ImportPSModule(new[] { "Microsoft.PowerShell.Management", "Microsoft.PowerShell.Utility" });

// Bundle and load custom modules shipped in an app-local directory.
string appModulesPath = Path.Combine(AppContext.BaseDirectory, "AppModules");
if (Directory.Exists(appModulesPath))
{
    iss.ImportPSModulesFromPath(appModulesPath);
}

using Runspace rs = RunspaceFactory.CreateRunspace(iss);
rs.Open();

using PowerShell ps = PowerShell.Create(rs);
ps.AddCommand("Get-Date");
foreach (PSObject result in ps.Invoke())
{
    Console.WriteLine(result);
}
```

For information about deploying the SDK `Modules` directory in RID-specific and self-contained builds,
see [Choosing the right PowerShell NuGet package](../../dev-cross-plat/choosing-the-right-nuget-package.md#self-contained-deployment-and-the-modules-directory).

## See Also

[Creating a constrained runspace](creating-a-constrained-runspace.md)

[Adding and invoking commands](adding-and-invoking-commands.md)
