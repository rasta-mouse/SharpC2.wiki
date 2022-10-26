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

Because the `/path/to/assembly` argument is marked as an `Artefact`, the client will attempt to read the file from your local hard disk.  It's also worth noting that unless otherwise specified, an argument is not an artefact, is optional and has no default value.  Therefore, `Optional: true` is superfluous but included above for clarity.

These can be leveraged to create short-hand commands.  For example:

```yaml
- Alias: klist
  Description: List Kerberos tickets
  Command: 17
  Arguments:
    - Name: assembly
      Artefact: true
      DefaultValue: C:\Tools\Rubeus.exe
    - Name: args
      DefaultValue: klist
```

This would behave in the same way as `execute-assembly C:\Tool\Rubeus.exe klist`, but without having to type it out all the time.

```text
1a879736ab # klist
[+] Tasked Drone to execute: C:\Tools\Rubeus\Rubeus\bin\Debug\Rubeus.exe klist
[+] Drone checked in, sent 471656 bytes
[+] Output received:


   ______        _
  (_____ \      | |
   _____) )_   _| |__  _____ _   _  ___
  |  __  /| | | |  _ \| ___ | | | |/___)
  | |  \ \| |_| | |_) ) ____| |_| |___ |
  |_|   |_|____/|____/|_____)____/(___/

  v2.1.0


Action: List Kerberos Tickets (Current User)

[*] Current LUID    : 0xc4e9f
```