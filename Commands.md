*When using a command with parameters, do not include the triangle <> brackets. e.g. if you wanted to get a random problem from DMOJ, you would do* `$random dmoj` *rather than* `$random <dmoj>`

## General
 - `$help` Sends you a list of my commands (obviously)
 - `$suggest <suggestion>` Sends me a suggestion
 - `$ping` Checks my ping to the Discord server
## Online Judge (DMOJ, Codeforces, AtCoder, WCIPEG, CSES integration)

Notice: Starting from July 31, 2020 support for WCIPEG may be discontinued as [PEG Judge will shut down at the end of July](https://wcipeg.com/announcement/9383)

### Account
 - `$login dmoj <token>` FOR DIRECT MESSAGING ONLY, logs you in using your DMOJ API token for problem submission
 - `$profile <user>` See a user's linked accounts
 - `$profile` See your linked accounts
 - `$whois <name>` Searches for a user on 4 online judges (DMOJ, Codeforces, AtCoder, WCIPEG) and GitHub
### Problems
 - `$submit <problem-code> <language> <script>` Submits to a problem on DMOJ (requires login)
 - `$submit ^ <language> <script>` Submits to the last DMOJ problem you got using the `$random` command (requires login)
 - `$random` Gets a random problem from DMOJ, Codeforces, AtCoder, WCIPEG, or CSES
 - `$random <online judge>` Gets a random problem from a specific online judge (DMOJ, Codeforces, AtCoder, WCIPEG, or CSES)
 - `$random <online judge> <points>` Gets a random problem from a specific online judge (DMOJ, Codeforces, AtCoder, or WCIPEG) with a specific number of points
 - `$random <online judge> <minimum> <maximum>` Gets a random problem from a specific online judge (DMOJ, Codeforces, AtCoder, or WCIPEG) within a specific point range
 - `$toggleRepeat` Toggles whether or not you want problems that you have already solved when performing a `$random` command (requires at least 1 linked account)
 - `$daily` Gets a random problem that updates every 24 hours (at midnight)
### Ratings and Names
 - `$toggleRanks` Toggles whether or not automatic DMOJ-based ranked roles are used in server (requires Manage Roles permission)
 - `$toggleNicks` Toggles whether or not automatic DMOJ-based nicknames are used in server (requires Manage Nicknames permission)
### Contests
 - `$sub <#channel>` Subscribes a channel to contest notifications (requires Manage Channels permission)
 - `$subs` Checks channels subscribed to contest notifications in a server
 - `$unsub <#channel>` Unsubscribes a channel to contest notifications (requires Manage Channels permission)
 - `$contests` Gets a random upcoming contest from DMOJ, Codeforces, or AtCoder
 - `$contests <#>` Gets a number of random upcoming contests from DMOJ, Codeforces, or AtCoder
 - `$contests all` Gets all upcoming contests from DMOJ, Codeforces, and AtCoder
 ## Programming
 - `$run <language> <stdin> <script>` Runs a script in one of 72 languages! (200 calls allowed daily for everyone)
 - `$whatis <query>` Searches for something on WCIPEG Wiki or Wikipedia
 ## Fun
 - `$motivation` Sends you some (emotional) support 😊
 - `$tea <user>` Sends a user a cup of tea (a pointless point system)
 - `$tea` Checks how many cups of tea you have
 - `$cat` Gets a random cat image