# saveinstance: () -> string
Saves the game to a file in the workspace folder and returns the file's name.
```lua
local FileName = saveinstance()
print(isfile(FileName)) --> true
```
# Returns
| Type&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; | Description&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; |
| :-------- | :------- |
| [string](https://create.roblox.com/docs/luau/strings) | The name of the saved file. |

# Test requirements
To pass the saveinstance test, the function must:
- Return the saved file's name as a string.
- Save the place to a file that exists.
- Write more than 1,000 bytes to the file, so it holds the place.
- Start the file with a `<roblox` header.
- Save a real place file that Roblox Studio can open.
- Save a folder that was just added to workspace, so the file holds the current game. This isn't checked for binary place files.
- Save the position of parts. This isn't checked for binary place files.
- Not let `FileName` save a file outside of the workspace folder.