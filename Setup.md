# Setting up TNLBOT

1. Login to your VPS, or your local system. I recommend using Ubuntu Server 16.04. You usually use ssh for this. 

2. Check if Python is installed. Do this by typing `python3`in your terminal. If you have version 3.5, you are done. I use 3.5.2. If it is not installed, install it by typing `sudo apt-get install python3` in your terminal.

3. There are two modules needed for this bot. You will need PRAW (Reddit tools) and discord.py. You will use pip for this, which should already be installed. You can install them by typing `pip install praw` and `pip install discord.py` in your terminal.

4. Download the bot to your PC. Type `git clone https://github.com/GeoffreyWesthoff/theNetherlandsBot-public.git` in your terminal. Now type `cd theNetherlandsBot-public` in your terminal.

5. Now you need to setup the bot.

## Setting up Reddit stickies.

1. You need to setup an application on reddit. Do this over at https://www.reddit.com/prefs/apps/. On the bottom of the page, setup a new app. You will need to give it a name, and a redirect uri. You can fill in anything, as long as you can use it as a page. www.yourdomain.com/redirect will suffice. 
It will look something like this. Remember the client id under personal script, and the secret. 
![It will look something like this](http://i.geoffreywesthoff.nl/QpEG3N.png)

2. Open example.ini with nano. Type `nano example.ini` in your terminal.

3. Fill in an user agent. Just chance /u/username to your reddit username. Also place the client id and secret in the spaces, replacing the examples. Finally enter your username and password, and choose a subreddit to monitor. If you live in a different timezone, adjust the timedelta. This is in seconds. Compare the the console output to your local time to make changes. You can also edit "check_time" to adjust the frequency of polling Reddit. Finally you can choose your own string for the announcement text.

4. Select an announcement channel. Enter development mode on Discord in Settings > Appearance, rightclick on the announcement channel and select Copy ID. Place it in the ini. Do the same for the moderation channel. 

5. Create an application on the Discord Developer site. You can do so here. https://discordapp.com/developers/applications/me
Give your application a name and continue. You will need to create a bot user, do so. Click "Show Token" at the bot user and copy it into bot_id.

6. Setup the mods of your server. You will need their full username and Discord tag. Follow the example.ini

7. Finally, you can choose which keywords trigger @everyone. Fill them in under everyonetexts. Want more? Use a comma.

Your bot should now be setup for Reddit posts.

## Setup your bot for modmail

You can ignore most of the Reddit parts for this.

1. Fill in your moderator only channel at mod_channel. Do the same for your report channel. You can copy a channel ID by enabling developer mode in Discord. (Settings > Appearance) and rightclicking the channel.

2. **IF YOU HAVE DONE REDDIT PART 5, YOU CAN SKIP THIS** 
Create an application on the Discord Developer site. You can do so here. https://discordapp.com/developers/applications/me
Give your application a name and continue. You will need to create a bot user, do so. Click "Show Token" at the bot user and copy it into bot_id. 

3. If you want, you can setup personallised strings for your report messages and PM's. Use $r [REPLY] [ID] to respond with a PM. The user ID you need will be posted in the footnote of the PM the user sent.

If this is done. Save nano and and exit. Run your bot with `python3 bot.py`. Don't forget to invite your bot. 






