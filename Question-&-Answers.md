## 1. How do I generally use LE Formatter?
I'd describe it in the following steps.
1. Manually open your LE files or let the program automatically open them for you.
2. Look at your first LE.
3. Take a glance at the In-game Exception Message and Script Exception Message at the top and bottom of the LE. They can occasionally contain good information.
4. Look at the Traceback. The Traceback shows the last steps of the game's script engine before the exception happened, with every row's script calling some function from the one below it. Because of this, **the bottom-most row in the Traceback happened the closest to the exception, while the top-most row happened the furthest from it**. As such, a mod's script being closer to the bottom of the Traceback means that it is more likely that the mod **might** be one of the mods that are causing your LEs. Look at what mods are mentioned in the Origin column. If the Origin column contains "Unknown" also take a glance at the script file column next to it and see if the path therein mentions any names or acronyms of a mod.
5. Go to the next opened LE and repeat the process until there are none left.

With that you should generally be able to make educated guesses as to which mod(s) **may** be responsible for your LEs. You can then remove said mod(s) and start the whole process over again until you have no more LEs.

Also, one thing to remember: **You most likely do not know better than a mod creator if their mod is broken. When approaching them try to be civil and search beforehand for them being asked the same questions you have.**

## 2. When will using LE Formatter be helpful and when will I still have to do the 50/50 method?
Generally, the best case for LE Formatter being helpful is if you updated your game and then almost immediatly get LEs. This is because LEs caused by game updates can very directly show that a mod is broken. As for non-game-update LEs that are caused by general script exceptions, LE Formatter can still be helpful, though at times it may not be, because of the way software works. Some of these cases are described further below.

Problems with CC (or .package files generally) may also manifest as LEs. For these, the In-game Exception Message and the Script Exception Message at the top and bottom may actually be more useful to look at, as things like Object IDs may be mentioned in them.

## 3. Can I use BE and/or MCCC while using LE Formatter?
Yes. The primary purpose of LE Formatter is being a last resort to when BE isn't able to provide you with a report, as you can even view the entire LE formatted on the very bottom of your BE report. BE's report also gives you a good summary as to what may be the problem, while LE Formatter just gives you information that you have to interpret yourself. MCCC's report is also useful if you want to upload it to a support Discord server, as some do accept these for reading your LEs.

As such, LE Formatter is mostly supposed to be a tool for not having to rely on other people. My personal recommendation would be trying the following steps until you find out what's causing your LEs:
1. Look at BE's report
2. Look at LE Formatter
3. Look at MCCC's report
4. Upload BE's or MCCC's report to a support Discord server
5. Removing all script mods and associated .packages
5. 50/50 method
6. Scorched earth method (Starting from scratch)

Also, to justify me putting LE Formatter before MCCC's report: As of 2026.01.11, MCCC does not include the In-game Exception Message in its report. This may not sound bad until you realize that you never get to see this message if you aren't on a lot. **For this reason it's also encouraged to install BE while using MCCC**, because - as of the previously mentioned date - MCCC seems to sometimes "swallow" LEs for only its own report if BE isn't also installed. So, if you only have MCCC installed you may also not see the In-game Exception Message in LE Formatter for certain LEs.

## 4. What if the LE Traceback doesn't mention any mod?

In this case, first check other LE files you may also have, as it could be because of a cascade of exceptions. If you also don't get any other reports from BE or MCCC, then you will probably have to do the 50/50 method. 

## 5. What if the Origin of a script in the Traceback is "Unknown"?
These rows contain script file paths that the program was not able to index and are either from:
1. A script that is dynamically created at runtime by a mod or the game
2. A script mod that you don't have installed
3. A script mod you just removed, which made the program re-index your Mods folder, and you still have the LE open

You can take a look at the specific row's "Script file" column to get a clue as to what mod it might be from. 

## 6. How likely is it that the bottom-most mod in the Traceback rows is the cause?
It is at least a good first indicator. It may however still not be the bottom-most mod, the 2nd most, the 3rd most or even any mod (See 10.) mentioned in the Traceback. It just gives you an overview of how close certain mods were to the exception when it happened, with the highest-most just being the least likely to be the actual cause.

Allegory: Chemist A (Mod A) adds something wrong to a concoction, to which Chemist B (Mod B) then adds onto and it explodes (causes an exception). While Chemist B (Mod B) is the direct cause (bottom-most in the Traceback), it is ultimately Chemist A's (Mod A's) fault. 

## 7. If the bottom-most mod is above some rows not belonging to a mod, is it then equally as likely to be broken?
Assuming that some part of TS4's scripts aren't broken (has happened before), then you can generally assume so. Though, you may want to look at the script file paths, if they are all over the place and you really have a lot below it then it may be less likely.

## 8. What if between rows belonging to mods are a lot of rows with base game script rows?
Similar case to 8. A mods can call something that will then call another mod. Unless there you really have a lot of rows between them, assume that this doesn't change much.

## 9. Can the cause of the exception also be a script mod that isn't mentioned in the Traceback?
**Yes!** If a script mod creates/calls some asynchronous code, like a callback (basically a piece of code that only gets run later), that causes an exception or e.g. a script mod is done with (mis)handling some data and that data only later causes an exception, then it will not be mentioned in the Traceback. In this case LE Formatter can not help you.

Allegory: Worker A (Mod A) finishes his shift and goes home (out of the Traceback), but has misplaced the tools (mishandles some data). Worker B (Mod B) then wants to start his shift, but cannot work as he can't find the tools (can't work with the data given). As such only Worker B (Mod B) will be seen as responsible (be seen in the Traceback).

## 10. Can it happen that an exception is actually caused by Mod A, but only if Mod B is also installed?
Yes. It can happen that Mod A only calls a script for compatibility if Mod B is also installed. If something changed, because of either a game update or a mod update, then it can happen that this causes an exception and one, both or none of these mods are mentioned in the Traceback. (See previous)

## 11. What if I deleted a mod, but still get LEs?
Well, first off, you shouldn't get any more mentions of that mod in your LEs. Otherwise you probably won't actually have removed the mod if its still mentioned in the Origins column. There can be very rare cases where, if Mod A isn't installed, Mod B will dynamically create scripts for compatibility that look like they belong to Mod A. For example, WW does so when Andrew's Pose Player isn't installed, so it can use the same data for poses. Rows with these scripts will always display "Unknown" as their Origin in LE Formatter.

Secondly, it depends on what LEs you're then getting. If it's basically the same LE with maybe just not the removed mod mentioned, then it may be that you removed the wrong mod. (Though perhaps keep it removed until you figures it out what it actually is.) If its a completely different LE then it can also be that there is also a second mod (or even more) that are currently causing LEs.

## 12. Can it also be that I'm actually missing a mod or have to update a mod when I get a lastException?
Yes. Though it can also be that a game update removed/renamed some part of a script that a script mod needs. It can also be that a mod update causes the same thing, if two mods have some sort of compatibility, which may not always be publicly announced.

For that one you may have to pay more attention to the In-game and Script Exception Messages.
If you find any of the following in the message it may be the case:
- "ModuleNotFoundError"
- "ImportError"
- "TypeError: <Function name>() takes <Number> arguments but <Other number> were given"
  - This one can either mean that a mod isn't updated for another or that a mod isn't updated for a game update, depending on what function was called.
Specifically, if it is a WW module, make sure that you don't have both Wonderful and Wicked installed. As having both installed makes it throw those exceptions.

## 13. What do I have to keep in mind when trying to find out what mods cause non-game-update LEs?
While you should generally also look at the In-game Exception Message and Script Exception Message, take special attention to them in this case. They may not always be useful, especially without modding knowledge, but can sometimes contain what may actually give you a clue. Looking at the Function Call column of the Traceback can very rarely also be useful.