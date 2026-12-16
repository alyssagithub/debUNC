# filtergc: (Type: string, Options: {Keys: {any}?, Values: {any}?, KeyValuePairs: {[any]: any}?, Metatable: table?, Name: string?, IgnoreExecutor: boolean?, IsCClosure: boolean?, ProtoCount: number?, ParameterCount: number?, IsVariadic: boolean?, Typeof: string?, HasMetatable: boolean?, MetatableKeys: {any}?, Constants: {any}?, Upvalues: {any}?, ConstantCount: number?, UpvalueCount: number?, Hash: string?, KeyTypes: {[any]: string}?, Script: LuaSourceContainer?}, ReturnOne: boolean?) -> {any} | any
Searches the garbage collector for functions, tables, threads or userdata that match the given options.
```lua
local Marker = {Secret = true}
print(filtergc("table", {Keys = {"Secret"}}, true) == Marker) --> true
```
# Aliases
| Name |
| :- |
| filter_gc |
# Parameters
| Parameter&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; | Description&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; |
| :-------- | :------- |
| Type: [string](https://create.roblox.com/docs/luau/strings) | Either table, function, thread or userdata. |
| Options: <pre>{<br>&nbsp;&nbsp;&nbsp;&nbsp;Keys: {any}?,<br>&nbsp;&nbsp;&nbsp;&nbsp;Values: {any}?,<br>&nbsp;&nbsp;&nbsp;&nbsp;KeyValuePairs: {[any]: any}?,<br>&nbsp;&nbsp;&nbsp;&nbsp;Metatable: table?,<br>&nbsp;&nbsp;&nbsp;&nbsp;Name: string?,<br>&nbsp;&nbsp;&nbsp;&nbsp;IgnoreExecutor: boolean?,<br>&nbsp;&nbsp;&nbsp;&nbsp;IsCClosure: boolean?,<br>&nbsp;&nbsp;&nbsp;&nbsp;ProtoCount: number?,<br>&nbsp;&nbsp;&nbsp;&nbsp;ParameterCount: number?,<br>&nbsp;&nbsp;&nbsp;&nbsp;IsVariadic: boolean?,<br>&nbsp;&nbsp;&nbsp;&nbsp;Typeof: string?,<br>&nbsp;&nbsp;&nbsp;&nbsp;HasMetatable: boolean?,<br>&nbsp;&nbsp;&nbsp;&nbsp;MetatableKeys: {any}?,<br>&nbsp;&nbsp;&nbsp;&nbsp;Constants: {any}?,<br>&nbsp;&nbsp;&nbsp;&nbsp;Upvalues: {any}?,<br>&nbsp;&nbsp;&nbsp;&nbsp;ConstantCount: number?,<br>&nbsp;&nbsp;&nbsp;&nbsp;UpvalueCount: number?,<br>&nbsp;&nbsp;&nbsp;&nbsp;Hash: string?,<br>&nbsp;&nbsp;&nbsp;&nbsp;KeyTypes: {[any]: string}?,<br>&nbsp;&nbsp;&nbsp;&nbsp;Script: LuaSourceContainer?,<br>}</pre> | What to search for, such as Keys or Name. |
| ReturnOne: [boolean?](https://create.roblox.com/docs/luau/booleans) | Whether to return the first match only. |
# Returns
| Type&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; | Description&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; |
| :-------- | :------- |
| {any} \| any | An array of matches, or the first match. |
# Options
| Option&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; | Description&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; |
| :-------- | :------- |
| Keys: [table?](https://create.roblox.com/docs/luau/tables) | For tables, keys that the table has to have. |
| Values: [table?](https://create.roblox.com/docs/luau/tables) | For tables, values that the table has to have. |
| KeyValuePairs: [table?](https://create.roblox.com/docs/luau/tables) | For tables, keys that the table has to have with those exact values. |
| Metatable: [table?](https://create.roblox.com/docs/luau/tables) | For tables, the metatable that the table has to have. |
| KeyTypes: [table?](https://create.roblox.com/docs/luau/tables) | For tables, keys that the table has to have, each with a value of the given `typeof`, like `{Detected = "function"}`. |
| Name: [string?](https://create.roblox.com/docs/luau/strings) | For functions, the name of the function. |
| Constants: [table?](https://create.roblox.com/docs/luau/tables) | For functions, constants that the function has to have, as returned by [debug.getconstants](debug/getconstants.md). |
| Upvalues: [table?](https://create.roblox.com/docs/luau/tables) | For functions, upvalues that the function has to have, as returned by [debug.getupvalues](debug/getupvalues.md). |
| ConstantCount: [number?](https://create.roblox.com/docs/luau/numbers) | For functions, how many constants the function has, counting every kind including nil, tables and functions. |
| UpvalueCount: [number?](https://create.roblox.com/docs/luau/numbers) | For functions, how many upvalues the function has. |
| Hash: [string?](https://create.roblox.com/docs/luau/strings) | For functions, the function's [getfunctionhash](getfunctionhash.md). |
| Script: [LuaSourceContainer?](https://create.roblox.com/docs/reference/engine/classes/LuaSourceContainer) | For functions, the script the function comes from. |
| IgnoreExecutor: [boolean?](https://create.roblox.com/docs/luau/booleans) | For functions and threads, whether to skip ones made by the executor. They're skipped unless this is false. |
| IsCClosure: [boolean?](https://create.roblox.com/docs/luau/booleans) | For functions, true to only match C functions and false to only match Lua functions. |
| ProtoCount: [number?](https://create.roblox.com/docs/luau/numbers) | For functions, how many inner functions the function has. |
| ParameterCount: [number?](https://create.roblox.com/docs/luau/numbers) | For functions, how many named parameters the function takes, not counting `...`. |
| IsVariadic: [boolean?](https://create.roblox.com/docs/luau/booleans) | For functions, whether the function takes `...`. |
| Typeof: [string?](https://create.roblox.com/docs/luau/strings) | For userdata, what `typeof` returns for it, like userdata or RBXScriptConnection. |
| HasMetatable: [boolean?](https://create.roblox.com/docs/luau/booleans) | For userdata, whether it has a metatable. |
| MetatableKeys: [table?](https://create.roblox.com/docs/luau/tables) | For userdata, keys that its metatable has to have. |

# Test requirements
To pass the filtergc test, the function must:
- Find a table by one of its keys, and return just that table when the third argument is `true`.
- Find a table by one of its values.
- Find a table by a key and value pair.
- Find a table by its metatable.
- Return exactly one table when only one table has the given key.
- Find a function by its name.
- Skip a function made by the executor when `IgnoreExecutor` is `true` or left out.
- Tell Lua functions apart from C functions with `IsCClosure`.
- Find a function by its number of inner functions with `ProtoCount`.
- Find a function by its parameters with `ParameterCount` and `IsVariadic`.
- Find a thread made by the executor when `IgnoreExecutor` is `false`, and skip it when it's `true` or left out.
- Find a userdata by `Typeof`, `HasMetatable` and `MetatableKeys`.
- Skip a userdata that has a metatable when `HasMetatable` is `false`.
- Find a function by its constants with `Constants`.
- Find a function by its upvalues with `Upvalues`.
- Find a function by its [getfunctionhash](getfunctionhash.md) with `Hash`.
- Find a table by the types of its keys' values with `KeyTypes`.
- Find a game script's function by the script it comes from with `Script`.
- Find a function by its number of constants with `ConstantCount`.
- Find a function by its number of upvalues with `UpvalueCount`.
- Leave out what doesn't fit `Constants`, `Upvalues`, `ConstantCount`, `UpvalueCount`, `Hash`, `KeyTypes` or `Script`, instead of ignoring them.