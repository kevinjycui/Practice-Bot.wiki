Hello! Thank you for inviting Practice Bot to your server! To begin, let's link your Discord account to your DMOJ and Codeforces accounts.
 
![](https://raw.githubusercontent.com/kevinjycui/Practice-Bot/master/static/bot_profile.png)

## Contents
 * [Connecting to DMOJ](https://github.com/kevinjycui/Practice-Bot/wiki/Quick-Start#connecting-to-dmoj)
 * [Connecting to Codeforces](https://github.com/kevinjycui/Practice-Bot/wiki/Quick-Start#connecting-to-codeforces)
 * [Using the bot](https://github.com/kevinjycui/Practice-Bot/wiki/Quick-Start#using-the-bot)

## Enable Direct Messaging for Authentication

First, ensure direct messaging is enabled. On Discord, you can go to **User Settings -> Privacy & Safety -> Allow direct messages from server members.**

![](https://raw.githubusercontent.com/kevinjycui/Practice-Bot/master/static/allow_dm.png)

## Connecting to DMOJ

Go to [https://dmoj.ca/edit/profile/](https://dmoj.ca/edit/profile/) and find the **API Token**. Hit Generate or Regenerate to get your token. This way, you can log in to Practice Bot and connect your DMOJ account to Discord. Do not share this token with anyone! 

![](https://raw.githubusercontent.com/kevinjycui/Practice-Bot/master/static/dmoj_api.png)

> _For your security, Practice Bot will NOT save your token, and it may be lost when the bot's cache is reset. However, once you log in once, your Discord is linked to your DMOJ account, and you will only need to use the connect command again to submit problems. Once you link your account once, you will be able to find problems that you haven't solved yet, be automatically assigned roles based on your DMOJ rating, and allow others to easily find your DMOJ account._

Using your API token, send the following command to the bot **through a direct message** ([ensure direct messaging is allowed](https://github.com/kevinjycui/Practice-Bot/wiki/Quick-Start#enable-direct-messaging-for-authentication)). You can delete this message once you've logged in for your security. Once this is complete, the bot will ask you to add a token to your profile as an added security measure. Note that this token is different from your DMOJ API token. 

![](https://raw.githubusercontent.com/kevinjycui/Practice-Bot/master/static/cn_dmoj1.png)

Go back to [https://dmoj.ca/edit/profile/](https://dmoj.ca/edit/profile/) and add the token to your profile

![](https://raw.githubusercontent.com/kevinjycui/Practice-Bot/master/static/cn_dmoj2.png)

Run the same command again and you should be connected!

![](https://raw.githubusercontent.com/kevinjycui/Practice-Bot/master/static/cn_dmoj3.png)

## Connecting to Codeforces

If you have a Codeforces account, you can connect to that too. Send the following command to the bot **through a direct message** ([ensure direct messaging is allowed](https://github.com/kevinjycui/Practice-Bot/wiki/Quick-Start#enable-direct-messaging-for-authentication)).

![](https://github.com/kevinjycui/Practice-Bot/blob/master/static/cn_cf1.png)

The bot will instruct you to submit to any public problem with the token as a comment in your code (the status of the problem does not matter). Go to a problem and submit a solution with the token (do this within 3 minutes of calling the connect command).

![](https://github.com/kevinjycui/Practice-Bot/blob/master/static/cn_cf2.png)

Finally, go back to your direct message and validate that you have sent the submission (you do not have to wait for your submission to go out of the queue).

![](https://github.com/kevinjycui/Practice-Bot/blob/master/static/cn_cf3.png)

## Using the bot

Now, go back to the server and try out the random command. This will get you any problem from AtCoder, Codeforces, CSES, DMOJ, Leetcode, or Szkopuł!

![](https://raw.githubusercontent.com/kevinjycui/Practice-Bot/master/static/random.png)

Use parameters to filter for certain types of problems!

![](https://raw.githubusercontent.com/kevinjycui/Practice-Bot/master/static/random_params1.png)
![](https://raw.githubusercontent.com/kevinjycui/Practice-Bot/master/static/random_params2.png)
![](https://raw.githubusercontent.com/kevinjycui/Practice-Bot/master/static/random_params3.png)

If you logged in, you can use the `togglerepeat` command to get only problems that you have not completed (DMOJ and Codeforces only).

![](https://raw.githubusercontent.com/kevinjycui/Practice-Bot/master/static/togglerepeat.png)

If you logged in, you can also use the `togglesuggest` command to get suggested problems based on problems you've solved (DMOJ and Codeforces only).

![](https://raw.githubusercontent.com/kevinjycui/Practice-Bot/master/static/togglesuggest.png)

Try submitting to a problem (DMOJ only).

![](https://raw.githubusercontent.com/kevinjycui/Practice-Bot/master/static/submit.png)

You can use `^` as the problem code to get the last (DMOJ) problem that you got using the random command.

If your code is too long to fit in a Discord message, upload the file directly instead!

![](https://raw.githubusercontent.com/kevinjycui/Practice-Bot/master/static/submit_previous.png)

That's all the basics to Practice Bot! Check out [the commands](https://github.com/kevinjycui/Practice-Bot/wiki/Commands) for a list of everything you can do. Have fun practicing!
