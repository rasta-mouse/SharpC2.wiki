[InlineExecute](https://github.com/rasta-mouse/SharpC2/blob/main/Drone/Commands/InlineExecute.cs) allows authors to create their own post-ex .NET assemblies which behave the same as the built-in Drone commands.  They are advantageous over ExecuteAssembly because they can tap into public methods and properties of the Drone itself.

Create a new .NET Framework Class Library within the SharpC2 solution and add a reference to the Drone project.  Create a new class and have it implement the `IDroneCommand` interface.  This will produce the following boilerplate code:

```c#
using System.Threading;
using System.Threading.Tasks;

using Drone.Interfaces;
using Drone.Models;

namespace Drone;

public class CustomClass : IDroneCommand
{
    public void Init(Drone drone)
    {
        throw new System.NotImplementedException();
    }

    public async Task Execute(DroneTask task, CancellationToken cancellationToken)
    {
        throw new System.NotImplementedException();
    }
}
```

The `Init` method brings in a reference to the core `Drone` class, which is required for sending data back to the Team Server.  You may access (and change) internal configurations of the Drone such as its sleep time and jitter, and access all of the internal helper functions and D/Invoke APIs.

The `Execute` method is called when a task is received with the command integer `18`.

For this simple example, let's just return the string "Hello World".

```c#
using System.Threading;
using System.Threading.Tasks;

using Drone.Interfaces;
using Drone.Models;

namespace Drone;

public class CustomClass : IDroneCommand
{
    private Drone _drone;
    
    public void Init(Drone drone)
    {
        _drone = drone;
    }

    public async Task Execute(DroneTask task, CancellationToken cancellationToken)
    {
        await _drone.SendOutput(task, "Hello World");
    }
}
```

Assuming a build path of `C:\Tools\SharpC2\HelloWorld\bin\Release\hello-world.dll`, we can setup the following YAML.

```yaml
- Alias: hello-world
  Description: Print "Hello World"
  Command: 18
  Arguments:
    - Name: assembly
      Artefact: true
      DefaultValue: C:\Tools\SharpC2\HelloWorld\bin\Release\hello-world.dll
```

```text
1a879736ab # hello-world
[+] Tasked Drone to execute: C:\Tools\SharpC2\HelloWorld\bin\Release\hello-world.dll
[+] Drone checked in, sent 5734 bytes
[+] Output received:

Hello World
```