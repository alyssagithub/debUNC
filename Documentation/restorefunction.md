# restorefunction: (FunctionOrHandle: function | string, Handle: string?) -> ()
Removes hooks made with [hookfunction](hookfunction.md) or [hookmetamethod](hookmetamethod.md). Give it a hook's handle to remove just that hook, or the function to remove every hook on it.
```lua
local function Greet()
	return "Hello"
end

hookfunction(Greet, function()
	return "Goodbye"
end)

restorefunction(Greet)
print(Greet()) --> Hello
```
# Aliases
| Name |
| :- |
| restore_func |
| restore_function |
| restorefunc |
| unhook_function |
| unhookfunction |
# Parameters
| Parameter&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; | Description&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; |
| :-------- | :------- |
| FunctionOrHandle: [function](https://create.roblox.com/docs/luau/functions) \| [string](https://create.roblox.com/docs/luau/strings) | The hooked function, or a hook's handle. |
| Handle: [string?](https://create.roblox.com/docs/luau/strings) | A hook's handle, to remove just that hook from the function. |
# Test requirements
To pass the restorefunction test, the function must:
- Return the original result after a LuaClosure, NewCClosure, or C function is restored, whether it was hooked with a LuaClosure, NewCClosure, or C function.
- Keep the function's original source after it's restored, so a C function still shows `[C]` in `debug.info`.
- Keep a C function's original error messages after it's restored.
- Remove every hook at once when the function was hooked more than once.
- Allow a restored function to be hooked and restored again.
- Only restore the function it's given.
- Undo a [hookmetamethod](hookmetamethod.md) hook when it's given the original metamethod function.
- Error when it's given something that isn't a function.
- Get a GUID handle from hookfunction and hookmetamethod as their second return value, different for every hook.
- Remove just the middle hook of three when it's given that hook's handle.
- Remove just one hook when it's given the function and that hook's handle.
- Leave the function as it is when it's given a handle whose hook was already removed.
- Error when it's given a handle from a different function's hook, without removing that hook.
- Remove just one [hookmetamethod](hookmetamethod.md) hook when it's given its handle.