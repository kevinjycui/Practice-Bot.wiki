Local setup of Practice Bot is a simple process, and if you are already familiar with the tools used, it may be even easier. If you require any clarifications in setting up the bot, feel free to send me an email at [me@kevincui.dev](mailto:me@kevincui.dev).

Note that the following instructions are for Unix/Linux only.

### Install prerequisites
Start by installing the prerequisites
```sh
$ apt update
$ apt install git python3-dev python3-pip
```

### Create database
Next, create the database. Practice Bot uses MySQL. Visit the [MariaDB site](https://downloads.mariadb.org/mariadb/repositories/) for installation and configuration instructions
```sh
$ mysql -uroot -p
mariadb> CREATE DATABASE practice;
mariadb> GRANT ALL PRIVILEGES ON practice.* to 'root'@'localhost' IDENTIFIED BY '<password>';
mariadb> exit
```

### Install requirements
Though not required, it is strongly recommended to create a virtual environment to keep your modules separate from your system package manager.
```sh
$ python3 -m venv env
$ . env/bin/activate
```

Next, clone the repository
```sh
(env) $ git clone https://github.com/kevinjycui/Practice-Bot.git
(env) $ cd Practice-Bot
```
Install the Python dependencies
```sh
(env) $ pip3 install -r requirements.txt
```

### Configuring bot
Copy the configuration file
```sh
(env) $ cp example_config.yml config.yml
```
Now, open `config.yml` and modify the values using your preferred text editor.

One of the values that you will need to add is `bot: token`. You will have to [create a bot account with the Discord Developer Portal](https://discordpy.readthedocs.io/en/latest/discord.html) to obtain this.

Once that is complete, open `connector.py` in your preferred text editor and uncomment the `make_db` function
Then, run the following to set up the database:
```sh
(env) $ python3 -c 'import connector; connector.make_db()'
```
This should throw some errors. You can ignore these.
```sh
/home/kevin/Practice-Bot/env/lib/python3.8/site-packages/pymysql/cursors.py:170: Warning: (1051, "Unknown table 'practice.servers'")
  result = self._query(query)
/home/kevin/Practice-Bot/env/lib/python3.8/site-packages/pymysql/cursors.py:170: Warning: (1051, "Unknown table 'practice.subscriptions_contests'")
  result = self._query(query)
/home/kevin/Practice-Bot/env/lib/python3.8/site-packages/pymysql/cursors.py:170: Warning: (1051, "Unknown table 'practice.users'")
  result = self._query(query)
Tables:
servers
subscriptions_contests
users
```
Once that's all done and good, deploy the bot
```sh
(env) $ python3 bot.py
```
Congratulations! The bot has been deployed. If all went well, it should display the following message once it goes online:
```sh
Logged in as
Practice Bot
bot_id
------
```
Terminate the bot using a Keyboard Escape `Ctrl+C` (`Cmd+C` for macOS).