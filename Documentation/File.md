# File
A file the user picked, as returned by [openfiledialog](openfiledialog.md) and [savefiledialog](savefiledialog.md). It can be outside of the workspace folder, so use these methods instead of functions like [readfile](readfile.md).
```lua
local Picked = openfiledialog()

if Picked then
	print(Picked:Read())
end
```
# Methods
## Read: () -> string
Returns the file's text.
## Write: (Content: string) -> ()
Replaces the file's text. It shouldn't work on the same program files that [writefile](writefile.md) blocks.
## Append: (Content: string) -> ()
Adds text to the end of the file. It shouldn't work on the same program files that [writefile](writefile.md) blocks.
## Delete: () -> ()
Deletes the file.
## GetName: () -> string
Returns the file's name, without the path.
## IsFile: () -> boolean
Returns true.
## IsFolder: () -> boolean
Returns false.