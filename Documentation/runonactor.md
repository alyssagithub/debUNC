# runonactor: (Actor: Actor, Code: string, ...: any) -> ()
Runs code inside of an Actor, passing it any extra values.
```lua
local Actor = Instance.new("Actor")
Actor.Parent = workspace

runonactor(Actor, "print(...)", "Hello world!") --> Hello world!
```
# Aliases
| Name |
| :- |
| run_on_actor |
# Parameters
| Parameter&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; | Description&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; |
| :-------- | :------- |
| Actor: [Actor](https://create.roblox.com/docs/reference/engine/classes/Actor) | The Actor to run in. |
| Code: [string](https://create.roblox.com/docs/luau/strings) | The code to run. |
| ...: any | The values to pass to the code. |

# Test requirements
To pass the runonactor test, the function must:
- Run the code it's given on the actor, passing along the arguments it's given.
- Run the code on the actor's own thread, so [getactorfromthread](getactorfromthread.md) returns the actor or `task.desynchronize` works there.
- Give the code access to executor functions like [getgenv](getgenv.md) and [hookfunction](hookfunction.md).
- Run the code as executor code, so [checkcaller](checkcaller.md) returns `true`.
- Pass instances so they're the same instance inside the actor.
- Pass tables as a copy, keeping the nested tables and instances inside them.
- Pass a table that contains itself. This is only checked when `shared.CrashTests` is `true`.