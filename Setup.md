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

2. Type `nano bot.py` in your console. You should get a text editor.

3. Fill in your info. User agent, is how you show Reddit what you are. You can use something like "sticky collection by /u/reddit. It is import to leave your reddit account in the User Agent. Also NEVER lie about your purpose. It will get you banned! Next up, the CLIENT ID you remembered earlier. Fill that in. Same goes for the secret. Now fill in your Reddit username and password. 

4. Now you need to choose which subreddit you want to monitor. You can just fill in the name, so `askreddit` for /r/askreddit. Do this for every text called SUBREDDIT.

5. Now you need to choose in which channel you want your announcements. Enter Discord developer mode in Settings > Appearance. Now right click your announcement channel and copy it's ID into every 'ANNOUNCEMENT_CHANNEL' you see. You can also have an everyone mention if the sticky contains a certain keyword. Use the examples I provided to set this up. Make it `['']` to not have any keywords.

6. You can set your now playing status by entering any text into 'MYGAME'

7. You can setup a restart command for moderators only. Enter the full Discord Name+Tag in `['MODS`]. For example ['You#0001','Friend#002']

8. Fill in your moderator only channel under 'MOD_CHANNEL'. If you don't have one, use the general chat. Get the ID the same way you did for the announcement channel.

9. Make a bot on Discord Developers. Get it's Bot Token when you create a new bot user, and paste it at client.run. This is always at the bottom on the page.

Your bot should now be setup for Reddit posts.

## Setup your bot for modmail

You can ignore most of the Reddit parts for this.

1. Fill in your moderator only channel under 'MOD_CHANNEL'. If you don't have one, use the general chat. Get the ID the same way you did for the announcement channel. I DO NOT RECOMMEND USING GENERAL FOR MODMAIL.

2. Fill in the channel you want the bot's PM's to be seen. Get the ID the same way you get any other channel ID.

3. Fill in the Bot ID, by making a bot user in Discord Developers. Copy it's bot token to the BOT_ID. It should always be at the bottom of the page.

If this is done. Save nano and and exit. Run your bot with `python3 bot.py`. Don't forget to invite your bot. 






