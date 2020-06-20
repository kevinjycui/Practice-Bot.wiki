Moderating your server with Practice Bot is very simple. As a moderator or admin, there are a few settings you may want to configure.

First off is setting the ranking system. As of now, ranked roles only support DMOJ. You can toggle this using the `$toggleRanks` command. Note that this will only work if you have the Manage Roles command

![](https://raw.githubusercontent.com/kevinjycui/Practice-Bot/master/screenshots/step8.png)

Members of the server can use the `$updateRank` command to assign their roles through their linked accounts.

![](https://raw.githubusercontent.com/kevinjycui/Practice-Bot/master/screenshots/step12.png)

Furthermore, you may want to set up one or more contest notification channels. Simple use the `$sub <#channel>` command to do so. You can then use the `$subs` command to see all contest notification channels in the server. Note that subscribing channels to contest notifications requires the Manage Channels command.

![](https://raw.githubusercontent.com/kevinjycui/Practice-Bot/master/screenshots/step9.png)

Contest notifications will look like this, whenever a new contest on DMOJ, Codeforces, or AtCoder is announced:

![](https://raw.githubusercontent.com/kevinjycui/Practice-Bot/master/screenshots/step11.png)

If you want to unsubscribe a channel from contest notifications, just use the `$unsub <#channel>` command.

![](https://raw.githubusercontent.com/kevinjycui/Practice-Bot/master/screenshots/step10.png)