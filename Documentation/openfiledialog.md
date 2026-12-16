# openfiledialog: (Options: {[string]: any}?) -> File?
> [!NOTE]
> **Niche**
>
> This function is not widely implemented by executors, so scripts should implement proper handling in the case of an executor being unable to use this.

Lets the user pick a file from anywhere on their computer, and returns it.
```lua
local Config = openfiledialog({
	extensionFilter = {"json"},
})

if Config then
	print(Config:GetName(), Config:Read())
end
```
# Parameters
| Parameter&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; | Description&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; |
| :-------- | :------- |
| Options: {[string]: any}? | The options below, all of them optional. |
# Options
| Option&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; | Description&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; |
| :-------- | :------- |
| title: [string?](https://create.roblox.com/docs/luau/strings) | The text in the title bar. |
| defaultPath: [string?](https://create.roblox.com/docs/luau/strings) | The folder the dialog opens in. |
| extensionFilter: [table?](https://create.roblox.com/docs/luau/tables) | The file extensions that can be picked, like `{"json"}`. |
# Returns
| Type&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; | Description&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; |
| :-------- | :------- |
| [File?](File.md) | The picked file, or nil if the user cancelled. |