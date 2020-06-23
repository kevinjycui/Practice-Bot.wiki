Moderating your server with Practice Bot is very simple. As a moderator or admin, there are a few settings you may want to configure.

First off is setting the ranking system. As of now, automatic ranked roles only support DMOJ. You can toggle this using the `$toggleRanks` command. Note that this will only work if you have the Manage Roles command.

![](https://raw.githubusercontent.com/kevinjycui/Practice-Bot/master/static/step8.png)

Similarly, the `$toggleNicks` command will toggle the option for automated nicknames based on DMOJ usernames.

Furthermore, you may want to set up one or more contest notification channels. Simple use the `$sub <#channel>` command to do so. You can then use the `$subs` command to see all contest notification channels in the server. Note that subscribing channels to contest notifications requires the Manage Channels command.

![](https://raw.githubusercontent.com/kevinjycui/Practice-Bot/master/static/step9.png)

Contest notifications will look like this, whenever a new contest on DMOJ, Codeforces, or AtCoder is announced:

![](https://raw.githubusercontent.com/kevinjycui/Practice-Bot/master/static/step11.png)

If you want to unsubscribe a channel from contest notifications, just use the `$unsub <#channel>` command.

![](https://raw.githubusercontent.com/kevinjycui/Practice-Bot/master/static/step10.png)