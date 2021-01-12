*When using a command with parameters, do not include the triangle <> brackets. e.g. if you wanted to get a random problem from DMOJ, you would do* `$random dmoj` *rather than* `$random <dmoj>`

If a command is not working it may be that the bot is missing [permissions](https://github.com/kevinjycui/Practice-Bot/wiki/Permissions)

See the [quick start](https://github.com/kevinjycui/Practice-Bot/wiki/Quick-Start) to get started.

See the [moderation guide](https://github.com/kevinjycui/Practice-Bot/wiki/Moderation) for server admins and moderators

## General
 - `$help` Sends you a list of my commands (obviously)
 - `$suggest <suggestion>` Sends me a suggestion
 - `$ping` Checks my ping to the Discord server
 - `$setprefix <prefix>` Changes the prefix of the server (requires Manage Server permission)
 - `$togglejoin` Toggles whether or not members not in the bot database receive a direct message containing login instructions upon joining the server (requires Administrator permission)

> *`$togglejoin` can also be called using `$tj`*

## Online Judge (AtCoder/Codeforces/CSES/DMOJ/LeetCode/Szkopuł/WCIPEG integration)

Notice: Starting from July 31, 2020 support for WCIPEG has be discontinued as [PEG Judge shut down at the end of July 2020](https://wcipeg.com/announcement/9383)

 - `$oj` Get status information about all online judges

 - `$oj <online-judge>` Gets status information about a specific online judge (AtCoder/Codeforces/CSES/DMOJ/LeetCode/Szkopuł/WCIPEG)

> AtCoder can be referred to as `atcoder`, `at`, or `ac`

> Codeforces can be referred to as `codeforces` or `cf`

> CodeChef can be referred to as `codechef`, `chef`, or `cc`

> CSES can be referred to as `cses`

> DMOJ can be referred to as `dmoj`

> LeetCode can be referred to as `leetcode`, `leet`, or `lc`

> Szkopuł can be referred to as `szkopuł` or `szkopul`

> TopCoder can be referred to as `topcoder`, `top`, or `tc`

> WCIPEG can be reffered to as `wcipeg` or `peg` *deprecated

### Authentication

Authentication commands are limited to direct messaging only for security reasons

 - `$connect dmoj <dmoj-api-token>` Connects your Discord account to your DMOJ account. Enables submission to DMOJ problems.
 - `$connect cf <codeforces-handle>` Initialises a session to connect your Discord account to your Codeforces account. Further instructions are given after the command is called.

> *`$connect` can also be called using `$cn`*

 - `$disconnect <online-judge>` Disconnects an account from your Discord account (DMOJ or Codeforces)

> *`$disconnect` can also be called using `$dc`*

### Account
 - `$user <@user>` See information about a user
 - `$user` See information about yourself

> *`$user` can also be called using `$u`*

 - `$serverinfo` See information about the server

> *`$serverinfo` can also be called using `$si`*

 - `$setcountry <country-name>` Sets the country that you are displayed as (this is done automatically if you connect your Codeforces account)
 - `$setcountry <iso>` Sets the country that you are displayed as (this is done automatically if you connect your Codeforces account)

### Problems
 - `$submit <problem-code> <language> <script>` Submits to a problem on DMOJ (requires login)
 - `$submit ^ <language> <script>` Submits to the last DMOJ problem you got using the `$random` command (requires login)

> *`$submit` can also be called using `$s`*

 - `$random` Gets a random problem from AtCoder, Codeforces, CSES, DMOJ, LeetCode, or Szkopuł
 - `$random <online-judge>` Gets a random problem from a specific online judge (AtCoder, Codeforces, CSES, DMOJ, LeetCode, or Szkopuł)
 - `$random <online-judge> <points>` Gets a random problem from a specific online judge (AtCoder, Codeforces, DMOJ, or LeetCode) with a specific number of points (refers to points for AtCoder and DMOJ, rating for Codeforces, and difficulty level for LeetCode)
 - `$random <online-judge> <minimum> <maximum>` Gets a random problem from a specific online judge (AtCoder, Codeforces, DMOJ, or LeetCode) within a specific point range (refers to points for AtCoder and DMOJ, rating for Codeforces, and difficulty level for LeetCode)

> *`$random` can also be called using `$r`*

 - `$togglerepeat` Toggles whether or not you want problems that you have already solved when performing a `$random` command (requires at least 1 linked account, currently only supported for DMOJ and Codeforces)

> *`$togglerepeat` can also be called using `$tr`*

 - `$togglesuggest` Toggles whether or not you want personalised suggested problems when performing a `$random` command (requires at least 1 linked account, currently only supported for DMOJ and Codeforces)

> *`$togglesuggest` can also be called using `$ts`*

### Ratings and Names
 - `$setsync <sync-source>` Sets what source ranked roles and nicknames are used in server (DMOJ, Codeforces, or OFF to turn automatic roles and nicknames off) (requires Manage Roles and Manage Nicknames permission)
 - `$setsync <sync-source> nick` Sets what source nicknames are used in server (DMOJ, Codeforces, or OFF to turn automatic roles and nicknames off) (requires Manage Roles and Manage Nicknames permission)
 - `$setsync <sync-source> role` Sets what source ranked roles are used in server (DMOJ, Codeforces, or OFF to turn automatic roles and nicknames off) (requires Manage Roles and Manage Nicknames permission)

> *`$setsync` can also be called using `$ss`*

### Contests
 - `$sub <#channel>` Subscribes a channel to all contest notifications, leave channel blank to sub current channel (requires Manage Channels permission)
 - `$sub <#channel> <online judges separated by space>` Subscribes a channel to selected contest notifications out of AtCoder, CodeChef, Codeforces, DMOJ, LeetCode, and TopCoder (requires Manage Channels permission)
 - `$subs` Checks channels subscribed to contest notifications in a server
 - `$unsub <#channel>` Unsubscribes a channel to all contest notifications, leave channel blank to unsub current channel (requires Manage Channels permission)
 - `$unsub <#channel> <online judges separated by space>` Unsubscribes a channel to selected contest notifications out of AtCoder, CodeChef, Codeforces, DMOJ, LeetCode, and TopCoder (requires Manage Channels permission)
 - `$contests` Gets a random upcoming contest from AtCoder, CodeChef, Codeforces, DMOJ, LeetCode, or TopCoder
 - `$contests <#>` Gets a number of random upcoming contests from AtCoder, CodeChef, Codeforces, DMOJ, LeetCode, or TopCoder
 - `$contests all` Gets all upcoming contests from AtCoder, CodeChef, Codeforces, DMOJ, LeetCode, and TopCoder
 - `$contests <online-judge>` Gets all upcoming contests from a specific online judge (AtCoder, CodeChef, Codeforces, DMOJ, LeetCode, or TopCoder)

> *`$contests` can also be called using `$c`*

 ## Programming
 - `$run <language> <stdin> <script>` Runs a script in one of 72 languages! (200 calls allowed daily for everyone)
 - `$whatis <query>` Searches for something on WCIPEG Wiki or Wikipedia

 ## Fun
 - `$motivation` Sends you some (emotional) support 😊
 - `$tea <@user>` Sends a user a cup of tea (a pointless point system)
 - `$tea` Checks how many cups of tea you have
 - `$cat` Gets a random cat image
