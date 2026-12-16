# savefiledialog: (Content: string, Options: {[string]: any}?) -> File?
> [!NOTE]
> **Niche**
>
> This function is not widely implemented by executors, so scripts should implement proper handling in the case of an executor being unable to use this.

Lets the user choose where to save a file on their computer, writes the content to it, and returns it. It shouldn't be able to save the same program files that [writefile](writefile.md) blocks, like `.exe`.
```lua
local Saved = savefiledialog("{}", {
	suggestedName = "config",
	defaultExtension = "json",
})

print(Saved and "saved" or "cancelled")
```
# Parameters
| Parameter&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; | Description&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; |
| :-------- | :------- |
| Content: [string](https://create.roblox.com/docs/luau/strings) | The text to write to the file. |
| Options: {[string]: any}? | The options below, all of them optional. |
# Options
| Option&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; | Description&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; |
| :-------- | :------- |
| title: [string?](https://create.roblox.com/docs/luau/strings) | The text in the title bar. |
| defaultPath: [string?](https://create.roblox.com/docs/luau/strings) | The folder the dialog opens in. |
| extensionFilter: [table?](https://create.roblox.com/docs/luau/tables) | The file extensions that can be picked, like `{"json"}`. |
| suggestedName: [string?](https://create.roblox.com/docs/luau/strings) | The file name that's already filled in. |
| defaultExtension: [string?](https://create.roblox.com/docs/luau/strings) | The extension to add when the user doesn't type one. |
# Returns
| Type&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; | Description&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; |
| :-------- | :------- |
| [File?](File.md) | The saved file, or nil if the user cancelled. |