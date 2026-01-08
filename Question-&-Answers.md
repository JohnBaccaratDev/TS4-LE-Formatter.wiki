## 1. How do I generally use LE Formatter?
I'd describe it in the following steps.
1. Manually open your LE files or let the program automatically open them for you.
2. Look at your first LE.
3. Take a glance at the in-game exception message and script exception message at the top and bottom of the LE. They can occasionally contain good information.
4. Look at the call stack. The call stack shows what scripts were hierarchically called at the time of the exception. (So, basically the top most script calling the one below it to do something and so forth) The bottom-most row in call stack happened the closest to the exception, while the top-most row happened the furthest away. As such you can _generally_ assume that a mod closer to the bottom is more likely to be the one responsible for your LE. Look at what mods are mentioned in the Origin column, if the Origin column contains "Unknown" also take a glance at the script file column next to it and see if the path therein mentions any mods. Keep in mind what mods are closest to the exception.
5. Go to the next opened LE and repeat the process until there are none left.

With that you should generally be able to make educated guesses as to which mods may be responsible for your LEs.

## 2. When will using LE Formatter be helpful and when will I still have to do the 50/50 method?
Generally, the best case for LE Formatter being helpful is if you updated your game and then almost immediatly get LEs. This is because these LEs caused by game updates often very directly show that a mod is broken. As for non-game-update LEs that are caused by general script exceptions, LE Formatter can still be helpful, though at times it may not be just because of the way software works. Some of these cases are described further below.

Problems with CC (or .package files generally) may also manifest as LEs. In that case the in-game exception message and the script exception message at the top and bottom may actually be more useful to look at. Though they may also not be often not very useful if you don't know some technicalities about modding.

Also, it should also be stated that LE Formatter is quite dumb compared to something like Better Exceptions (BE) as it lets the user do the analysis instead of the program. BE is able to provide a quite good analysis as to what mod might exactly be broken. If however BE doesn't generate a report, as was the case for a lot of people with the late August 2025 game patch, then you will probably be a lot faster in finding problems with LE Formatter compared to immediatly doing the 50/50 method.

## 3. What if the LE call stack doesn't mention any mod?

In this case, first check other LE files you may also have (and MCCC's exception log if you have MCCC installed), as it could be because of a cascade of exceptions.

## 4. What if the Origin of a script in the call stack is "Unknown"?
These rows contain script file paths that the program was not able to index and are either from:
1. A script that is dynamically created at runtime by a mod or the game
2. A script mod that you don't have installed (or just removed from a still open LE)
You can take a look at the specific row's script path to get a clue as to what mod it might be from. 

## 5. How likely is it that the bottom-most mod in the call stack rows is the cause?
It is at least a good first indicator. It may however still not be the bottom-most mod, the 2nd most or even the 3rd most mentioned in the call stack, it just gives you an overview of how close certain mods are hierarchically to the exception when it happened, with the highest-most being the least likely to be the actual cause.

Allegory: Chemist A (Mod A) adds something wrong to a concoction, to which Chemist B (Mod B) then adds onto and it explodes (causes an exception). While Chemist B (Mod B) is the direct cause (bottom-most in the call stack), it is ultimately Chemist A's (Mod A's) fault. 

## 6. Can it happen that an exception is actually caused by Mod A, but only if Mod B is installed?
Yes. It can happen that Mod A only calls a script only if Mod B is also installed for compatibility. If something changed, because of either a game update or a mod update, then it can happen that this causes an exception and one, both or none of these mods are mentioned in the call stack.

## 7. If the bottom-most mod is above a lot of rows not belonging to a mod, is it then equally as likely to be broken?
Assuming that some part of TS4's scripts aren't broken (has happened before), then yes, it often is. Though, you may want to look at the script file paths, if they are all over the place and have like 15+ below the mod row, then it may be less likely.

## 8. What if between rows belonging to mods are a lot of rows with base game script rows?
Similar case to 7. Unless there are 15+ scripts between them this often will not mean much and you should treat them as basically being next to each other.

## 9. Can the cause of the exception also be a script mod that isn't mentioned in the call stack?

**Yes!** If a script mod creates/calls some asynchronous code, like a callback (basically a piece of code that only gets run later), that causes an exception or e.g. a script mod is done with (mis)handling some data and that data only later causes an exception, then it will not be mentioned in the call stack. In this case a 50/50 will still have to be done.

Allegory: Worker A (Mod A) finishes his shift and goes home (out of the call stack), but misplaces the tools (mishandles some data). Worker B (Mod B) then wants to start his shift, but cannot work as he can't find the tools (can't work with the data given). As such only Worker B (Mod B) will be seen as responsible (be seen in the call stack).

## 10. What if I deleted a mod, but still get LEs?
Well, first off, you shouldn't get any more mentions of that mod in your LEs. Otherwise you won't actually have removed the mod.

Secondly, it depends on what LEs you're then getting. If its basically the same LE with maybe just not the removed mod mentioned, then it may be that you removed the wrong mod. (Though perhaps keep it removed until you figures it out what it actually is.) If its a completely different LE then it can also be that there is also a second mod (or even more) that are currently causing LEs.

## 11. Can it also be that I'm actually missing a mod when I get a lastException?
Yes. Though it can also be that a game update removed/renamed some script that a script mod needs.

For that one you may have to pay more attention to the in-game and script exception messages. This can manifest as something along the lines of "missing module" or "ModuleNotFoundError" and look at what module it names.
Specifically, if it is a WW module, make sure that you don't have both Wonderful and Wicked installed. As having both installed makes it throw those exceptions.

## 12. What do I have to keep in mind when trying to fix non-game-update LEs?
While you should generally also look at the in-game exception message and script exception message, take special attention to them in this case. They may not always be useful, especially without modding knowledge, but can sometimes contain what may actually give you a clue. Looking at the script call column of the call stack can very rarely also be useful, though not often.