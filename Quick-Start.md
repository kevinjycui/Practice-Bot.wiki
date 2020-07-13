Hello! Thank you for inviting Practice Bot to your server! To begin, let's link your Discord account to your DMOJ and Codeforces accounts.
 
![Step 1](https://raw.githubusercontent.com/kevinjycui/Practice-Bot/master/static/step1.PNG)

## Contents
 * [Connecting to DMOJ](https://github.com/kevinjycui/Practice-Bot/wiki/Quick-Start#connecting-to-dmoj)
 * [Connecting to Codeforces](https://github.com/kevinjycui/Practice-Bot/wiki/Quick-Start#connecting-to-codeforces)
 * [Using the bot](https://github.com/kevinjycui/Practice-Bot/wiki/Quick-Start#using-the-bot)

## Enable Direct Messaging for Authentication

First, ensure direct messaging is enabled. On Discord, you can go to **User Settings -> Privacy & Safety -> Allow direct messages from server members.**

![Step 0](https://raw.githubusercontent.com/kevinjycui/Practice-Bot/master/static/step0.png)

## Connecting to DMOJ

Go to [https://dmoj.ca/edit/profile/](https://dmoj.ca/edit/profile/) and find the **API Token**. Hit Generate or Regenerate to get your token. This way, you can log in to Practice Bot and connect your DMOJ account to Discord. Do not share this token with anyone! 

![Token](https://raw.githubusercontent.com/kevinjycui/Practice-Bot/master/static/step13.PNG)

> _For your security, Practice Bot will NOT save your token, and it may be lost when the bot's cache is reset. However, once you log in once, your Discord is linked to your DMOJ account, and you will only need to log in again to submit problems. Besides submitting to problems on DMOJ, logging in allows you to find problems that you haven't solved yet, automatically assigns you a role based on your DMOJ rating, and allows others to easily find your DMOJ account._

Using your API token, send the following command to the bot **through a direct message** ([ensure direct messaging is allowed](https://github.com/kevinjycui/Practice-Bot/wiki/Quick-Start#enable-direct-messaging-for-authentication)). You can delete this message once you've logged in for your security.

![Step 2](https://raw.githubusercontent.com/kevinjycui/Practice-Bot/master/static/step2.PNG)

## Connecting to Codeforces

If you have a Codeforces account, you can connect to that too. Send the following command to the bot **through a direct message** ([ensure direct messaging is allowed](https://github.com/kevinjycui/Practice-Bot/wiki/Quick-Start#enable-direct-messaging-for-authentication)).

![Step 15](https://github.com/kevinjycui/Practice-Bot/blob/master/static/step15.png)

The bot will instruct you to submit to any public problem with the token as a comment in your code (the status of the problem does not matter). Go to a problem and submit a solution with the token (do this within 3 minutes of calling the connect command).

![Step 14](https://github.com/kevinjycui/Practice-Bot/blob/master/static/step14.png)

Finally, go back to your direct message and validate that you have sent the submission (you do not have to wait for your submission to go out of the queue).

![Step 16](https://github.com/kevinjycui/Practice-Bot/blob/master/static/step16.png)

## Using the bot

Now, go back to the server and try out the random command. This will get you any problem from DMOJ, Codeforces, AtCoder, WCIPEG, CSES, or Szkopuł!

![Step 3](https://raw.githubusercontent.com/kevinjycui/Practice-Bot/master/static/step3.PNG)

Use parameters to filter for certain types of problems!

![Step 4](https://raw.githubusercontent.com/kevinjycui/Practice-Bot/master/static/step4.PNG)

If you logged in, you can use the togglerepeat command to get only problems that you have not completed (DMOJ and Codeforces only).

![Step 5](https://raw.githubusercontent.com/kevinjycui/Practice-Bot/master/static/step5.png)

Try submitting to a problem (DMOJ only).

![Step 6](https://raw.githubusercontent.com/kevinjycui/Practice-Bot/master/static/step6.PNG)

You can use `^` as the problem code to get the last (DMOJ) problem that you got using the random command.

If your code is too long to fit in a Discord message, upload the file directly instead!

![Step 7](https://raw.githubusercontent.com/kevinjycui/Practice-Bot/master/static/step7.PNG)

That's all the basics to Practice Bot! Check out [the commands](https://github.com/kevinjycui/Practice-Bot/wiki/Commands) for a list of everything you can do. Have fun practicing!
