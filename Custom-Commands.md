The Drone has [internal commands](https://github.com/rasta-mouse/SharpC2/tree/main/Drone/Commands) which make up its core functionality, each referenced by a unique integer.  For example, [ListDirectory](https://github.com/rasta-mouse/SharpC2/blob/main/Drone/Commands/ListDirectory.cs) is `10` and [ExecuteAssembly](https://github.com/rasta-mouse/SharpC2/blob/main/Drone/Commands/ExecuteAssembly.cs) is `17`.  A [DroneTask](https://github.com/rasta-mouse/SharpC2/blob/main/Drone/Models/DroneTask.cs) specifies which command should be executed, along with any arguments etc.

The Drone itself has no concept of "friendly" command names such as `ls` or `execute-assembly`.  Instead, these are defined on the [client side](https://github.com/rasta-mouse/SharpC2/tree/main/Client/Commands), where a command "alias" is mapped to the relevant command integer.  Client commands are defined in YAML format - each has an alias, description, command integer, and an array of arguments.  An argument has a name, can be optional, can have a default value, and can be tagged as being an artefact (i.e. a file).

The YAML definition for an `ls` command could look like this:

```yaml
- Alias: ls
  Description: List a directory
  Command: 10
  Arguments:
    - Name: path
      Optional: true
```

Similarly, the definition for `execute-assembly` could be:

```yaml
- Alias: execute-assembly
  Description: Load a .NET assembly and call its Entry Point
  Command: 17
  Arguments:
    - Name: /path/to/assembly
      Optional: false
      Artefact: true
    - Name: args
      Optional: true
```

Because the `/path/to/assembly` argument is marked as an `Artefact`, the client will attempt to read the file from your local hard disk.  It's also worth noting that unless otherwise specified, an argument is not an artefact, is optional and has no default value.  Therefore, `Optional: true` is superfluous but included here for clarity.

You may define multiple aliases against the same command integer which is useful for creating easy short-cuts for regularly used commands.  For example, if we wanted to create a `klist` command using [Rubeus](https://github.com/GhostPack/Rubeus), we could do:

```yaml
- Alias: klist
  Description: List Kerberos tickets
  Command: 17
  Arguments:
    - Name: /path/to/assembly
      Artefact: true
      DefaultValue: C:\Tools\Rubeus.exe
    - Name: args
      DefaultValue: klist
```

This would be the equivalent of `execute-assembly C:\Tools\Rubeus.exe klist`.

Combining this with [InlineExecute](https://github.com/rasta-mouse/SharpC2/blob/main/Drone/Commands/InlineExecute.cs) is the best way to extend Drone functionality.