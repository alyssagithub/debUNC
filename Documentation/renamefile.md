# renamefile: (Path: string, NewName: string) -> ()
> [!NOTE]
> **Niche**
>
> This function is not widely implemented by executors, so scripts should implement proper handling in the case of an executor being unable to use this.

Renames a file or folder in the workspace folder, keeping it in the same folder. Use [movefile](movefile.md) to move it somewhere else.
```lua
makefolder("Logs")
writefile("Logs/Log.txt", "Hello world!")
renamefile("Logs/Log.txt", "Old Log.txt")
print(isfile("Logs/Old Log.txt")) --> true
```
# Parameters
| Parameter&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; | Description&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; |
| :-------- | :------- |
| Path: [string](https://create.roblox.com/docs/luau/strings) | The current path. |
| NewName: [string](https://create.roblox.com/docs/luau/strings) | The new name, not a path. |

# Test requirements
To pass the renamefile test, the function must:
- Rename the file inside the folder it's already in.
- Remove the file with the old name.
- Keep the file's text.
- Not let `NewName` save a file outside of the workspace folder.
