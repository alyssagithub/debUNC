# getrunningscripts: (IncludeCore: boolean?) -> {LuaSourceContainer}
Returns every script that's currently running.
```lua
for _, RunningScript in getrunningscripts() do
	print(RunningScript:GetFullName())
end
```
# Aliases
| Name |
| :- |
| get_running_scripts |
# Parameters
| Parameter&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; | Description&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; |
| :-------- | :------- |
| IncludeCore: [boolean?](https://create.roblox.com/docs/luau/booleans) | Whether to also include scripts in CoreGui and CorePackages. Defaults to `false`. |
# Returns
| Type&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; | Description&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; |
| :-------- | :------- |
| {[LuaSourceContainer](https://create.roblox.com/docs/reference/engine/classes/LuaSourceContainer)} | An array of scripts. |
# Test requirements
To pass the getrunningscripts test, the function must:
- Leave out disabled scripts.
- Include at least one running LocalScript from PlayerScripts.
- Return only scripts.
- List each script only once.
- Leave out scripts in CoreGui and CorePackages by default.
- Include scripts in CoreGui or CorePackages when `IncludeCore` is `true`.