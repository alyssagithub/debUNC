# debUNC (debunk Unified Naming Convention)
like sUNC and UNC but better (made by vice (@wtits) on discord)

feel free to make an issue or PR whenever you have a suggestion, bug, or feedback you think would improve your use of this

all custom functions that debUNC tests are documented in [Documentation](Documentation)

reasons why i made this:
1. sUNC is obfuscated, sure u can ask the developers for the source code in order to debug but that's just an unnecessary step (it supposedly exists to stop devs trying to fake results, which is a poor excuse as you can just try the functions outside the sUNC test to realise they don't work)
2. sUNC's tests fail even though the function works (and vice versa), which atp, what is the test even for?
3. sUNC and UNC don't test ALL of the functions many scripts use, only the most necessary, which makes it so even with a 100% score it's not supporting every script's function use (e.g., volt and syn v3 docs have more functions)
4. sUNC and UNC don't display the executor's version in test results (only the date performed), making it easy for people to misinform with outdated results
5. sUNC and UNC aren't made by me (i want to be famous)
# Loadstring
```lua
loadstring(game:HttpGet("https://github.com/alyssagithub/debUNC/raw/main/debUNC.luau"))()
```
# Settings
```lua
shared.LogResults = true
loadstring(game:HttpGet("https://github.com/alyssagithub/debUNC/raw/main/debUNC.luau"))()
```
- `shared.DebugMode = true`: runs every test one at a time so you can find the function that crashes or freezes your roblox
- `shared.CrashTests = true`: runs tests that crash certain executors
- `shared.LogResults = true`: saves the results to a file in your workspace's debUNC logs folder
- `shared.TeleportTests = true`: rejoins the game first to test queueonteleport and clearqueueonteleport, then runs debUNC again
- `shared.Tests = {"getgenv", "debug.getconstant"}`: only runs the tests in the list, using the same names debUNC shows in its results
- `shared.SkipTests = {"messagebox"}`: skips the tests in the list
- `shared.CustomTests = {mytest = function() assert(myfunction() == 1) end}`: runs your own tests with the others, a test fails if its function errors, and they don't count toward the score

When debUNC finishes, the results are in `shared.debUNCResults` so your own scripts can read them
```lua
print(shared.debUNCResults.Score)

for Name, Test in shared.debUNCResults.Tests do
    print(Name, Test.Result, Test.Message, Test.Seconds, Test.Custom)
end
```
# Confirmed results
executor scores/results have been moved to our discord server
