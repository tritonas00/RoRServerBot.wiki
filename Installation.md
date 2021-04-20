# Table of Contents

- [Introduction](#introduction)
- [Prerequisites](#prerequisites)
- [IRC server](#irc-server)
- [Windows installation](#windows-installation)
  * [Installing Python](#installing-python)
  * [Downloading the bot](#downloading-the-bot)
  * [Different Python directory](#different-python-directory)
  * [Configuration](#configuration)
  * [Running the bot](#running-the-bot)
- [Linux installation](#linux-installation)
  * [Checking Python version](#checking-python-version)
  * [Downloading the bot](#downloading-the-bot-1)
  * [Configuration](#configuration-1)
  * [Running the bot](#running-the-bot-1)
- [Bot identification](#bot-identification)
- [Making the bot a server admin](#making-the-bot-a-server-admin)
- [Troubleshooting](#troubleshooting)
  * [Bot doesn't connect to IRC](#bot-doesn-t-connect-to-irc)
  * [Bot doesn't join RoR server](#bot-doesn-t-join-ror-server)
  * [Other errors](#other-errors)

# Introduction

This page will guide you though the setup of the Rigs of Rods multiplayer bot. 
This tutorial assumes you have a RoRNet 2.42 server already setup and running. If not, see the [Multiplayer server setup page](https://docs.rigsofrods.org/gameplay/multiplayer-server-setup/).

# Prerequisites

- Windows or APT-based (e.g. Ubuntu) Linux system
- RoRNet 2.42 multiplayer server 
- Python 2.7.3 - 2.7.17
- IRC server (highly recommended, but optional)
- A brain, basic computer knowledge, and some patience

# IRC server 

To provide server output and control, the bot connects to an IRC server. We highly recommend you create your own private IRC server using [InspIRCd](http://www.inspircd.org/) or [UnrealIRCd](https://www.unrealircd.org/). But you can use a public IRC server instead, such as Freenode.

If you find setting up your own IRC server to be too difficult or you simply only care about the in-game features, you have the option to disable IRC support. 
However, this will greatly limit the bot's functionality:

- No server output/control outside of RoR 
- Only in-game commands can be used 
- If the event of a server crash, you will have to kill and restart the bot, rather than just typing `!connect` in IRC

This will be discussed further in the configuration section. 

# Windows installation

## Installing Python

First, Download the latest version of Python 2.7 (2.7.17) for your OS type (64-bit or 32-bit):

[64-bit](https://www.python.org/ftp/python/2.7.17/python-2.7.17.amd64.msi)

[32-bit](https://www.python.org/ftp/python/2.7.17/python-2.7.17.msi)

Once downloaded, double-click to run the setup.

The setup will first ask you to install for just you or all users. Leave the default selected and click Next.

![Python1](https://i.imgur.com/OQEemux.png)

By default, Python will be installed to `C:\Python27`. It is recommended to install to the default directory as it'll save you from doing an extra step later.
Click Next.

![Python2](https://i.imgur.com/aWmoCxt.png)

Leave the default options selected and click Next.

![Python3](https://i.imgur.com/vJUT8sS.png)

The installation of Python will begin. Once finished, click Next and restart your PC when prompted.

![Python4](https://i.imgur.com/mG9gdSb.png)

![Python5](https://i.imgur.com/gEdLFyX.png)

Python has been installed. 

## Downloading the bot 

Download the latest release zip from the [Releases](https://github.com/CuriousMike56/RoRServerBot/releases) page. 

Extract the zip into a new directory that's easy to access, preferably in the same folder as your server files:

![Extracted](https://i.imgur.com/MTiSSNv.png)

## Different Python directory

This step is only required if you installed Python into a different directory. 

If you installed Python in the default directory (`C:\Python27`), skip this section.

In the bot directory, right click `start_bot.bat` then click `Edit` to open the file in Notepad.

If you get a Windows SmartScreen warning, click `More info` then  `Run anyway`:

![SmartScreen](https://i.imgur.com/2V2uBgh.png)

![Notepad](https://i.imgur.com/yCTiYLJ.png)

If you installed Python into a different location, for example `C:\Program Files\Python27\python.exe`, change `C:\Python27\python.exe` to that directory. Example:

```
C:\Python27\python.exe -B services_start.py
pause
```

would become

```
C:\Program Files\Python27\python.exe -B services_start.py
pause
```

Save and close the file. 

## Configuration

To setup the bot's configuration, see the [Configuration](https://github.com/CuriousMike56/RoRServerBot/wiki/Configuration) page. Once you're done configuring, return to this page to run the bot.

## Running the bot 

Finally, to start the bot, double-click `start_bot.bat`.

If you get a Windows SmartScreen warning, click `More info` then  `Run anyway`:

![SmartScreen](https://i.imgur.com/2V2uBgh.png)

If everything has been setup correctly, after a few seconds the bot should connect to IRC (if enabled) and join the server!

![BotStarted](https://i.imgur.com/qwL59eR.png)

![IRC](https://i.imgur.com/OLD1ckq.png)

# Linux installation

For this tutorial I will assume you're running on a APT-based system (e.g. Ubuntu), have `sudo` (root) access and have `wget`/`unzip`/`screen` installed.

## Checking Python version

Open a terminal (CTRL+ALT+T) and type `python2`.  The output depends on your system/Linux distribution.

If you receive the following, Python 2.7 is already installed, you can continue onto the next section.

```
Python 2.7.17 (default, Nov  7 2019, 10:07:09) 
[GCC 9.2.1 20191008] on linux2
Type "help", "copyright", "credits" or "license" for more information.
```

If Python 2.7 isn't installed, you will receive the following:

```
Command 'python2' not found, but can be installed with:

sudo apt install python2          # version 2.7.17-1, or
sudo apt install python2-minimal  # version 2.7.17-1
```

Install Python 2.7 by executing:

```
sudo apt install python2
```

Once installed, test it by typing `python2`.  You should now receive the same welcome message as the first example. 

To exit Python, type `quit()`.

## Downloading the bot 

First, create a directory where you want the bot files to be located. For this tutorial, I will create a folder in my home directory:

```
cd ~
mkdir RoRServerBot
```

Change into that directory:

```
cd RoRServerBot
```

In a web browser, open the [Releases](https://github.com/CuriousMike56/RoRServerBot/releases) page.

Right click the link to the latest release zip (`RoRServerBot-2020.03.zip`  at the time of writing) and click `Copy link location`

Return to the terminal and type the following to download the release zip:

```
wget <zip link>
```

Replace `<zip link>` with the link you copied earlier. Example:

```
wget https://github.com/CuriousMike56/RoRServerBot/releases/download/2020.03/RoRServerBot-2020.03.zip
```

Once downloaded, Extract the zip contents:

```
unzip RoRServerBot-2020.03.zip
```

Replace ` RoRServerBot-2020.03.zip` with the latest release name if required.

You should now have the bot files in the directory you created earlier. Confirm by typing `dir`:

```
configuration-example.xml  README.md	  RoRServerBot-2020.03.zip  TruckToName.py
ircclient.py	   recordings	  services_start.py
IRC_client.py	   RoR_client.py  start_bot.bat
irclib.py	   RoRnet.py	  truckname\ extractor
```

Delete the zip as it is no longer required:

```
rm RoRServerBot-2020.03.zip 
```

## Configuration

To setup the bot's configuration, see the [Configuration](https://github.com/CuriousMike56/RoRServerBot/wiki/Configuration) page. Once you're done configuring, return to this page to run the bot.

## Running the bot 

Since the bot will exit if the terminal is closed, we will use `screen` to keep the bot alive. 

Create a screen session by typing:

```
screen -S rorbot
```

This will open a new screen session with the name `rorbot`.

And finally, to run the bot type:

```
python2 -B services_start.py
```

The `-B` is important as it prevents the bot directory from being cluttered by `.pyc` files.

To detach from the screen session, press `CTRL+A` then `d`.

To rejoin the screen session, type `screen -r rorbot`.

If the session needs be killed, press `CTRL+A` then `k`, followed by `y` to confirm.

If everything has been setup correctly, after a few seconds the bot should connect to IRC (if enabled) and join the server!

![RunningBotLinux](https://i.imgur.com/VO7LVTH.png)

![IRC](https://i.imgur.com/OLD1ckq.png)

# Bot identification

In order to use admin-only commands in IRC, you must first authenticate with the bot. 

Type the following in IRC:

```
/msg botName identify aUsername aPassword
```

`botName` being the name of your bot and `aUsername aPassword` being the login info you set in `configuration.xml`.

If successful, the bot will reply

```
[syst] You are now identified as global admin
```

If login fails, make sure you've set the correct info in your configuration file.

# Making the bot a server admin 

In order for the bot to use moderation commands such as `!kick` or `!ban`, the bot must be an admin on your server. 

First, open `configuration.xml` and find the following in the `RoRclient` section:

```
<user name="Services" token="515cf64ec28c445ca5786ec7122d7154" language="en_US" />
```

The token is like a password, it must be unique. To make it as unique as possible,  use [guidgenerator.com](https://guidgenerator.com/) to generate a GUID.

Replace `token="515cf64ec28c445ca5786ec7122d7154"` with the GUID you generated. Example:

```
token="49b861b0-f5a1-4e1f-a5e5-461339bcdeb1" 
```

**IMPORTANT: Do NOT use the example tokens to make your bot admin! This is the unhashed token, anyone could copy it into their RoR settings and become admin on your server!**

Save the file and launch the bot. 

Now open your server's log file (located in `logs\server.log`) and search for your bot's username. You should find the following:

```
New client: TestBot (en_US), using RoR_bot 2020.03, with token 7D2655CFF4038F1C67E40313F4B1676B27E05116
```

`7D2655CFF4038F1C67E40313F4B1676B27E05116` is your bot's hashed token. Copy it as you'll need it for the next step.

Now open your server's auth file (located in `config\server.auth`) and add the following to the bottom of the file:

```
9 7D2655CFF4038F1C67E40313F4B1676B27E05116 botName
```

Replace `7D2655CFF4038F1C67E40313F4B1676B27E05116` with your hashed token and `botName` with your bot's username.

Save the file and restart your server. Your bot should now be admin!

![BotAdmin](https://i.imgur.com/aORWfzC.png)

# Troubleshooting

## Bot doesn't connect to IRC

If the bot fails to connect to IRC, check your configuration's IRCclient section. Use the same settings in your IRC client to make sure they're correct.

## Bot doesn't join RoR server 

If the bot fails to connect to your RoR server, check the info in your configuration's RoRclient section. To test the same settings in-game, click `Multiplayer` -> `Direct IP`. and try connecting yourself using the same settings.

## Other errors

If you receive an error not listed here, please create a thread in [the correct support subforum](https://forum.rigsofrods.org/forums/webservices-support.9/) or join  [our Discord server](https://discord.gg/rigsofrods) and describe your issue in the #support channel. Thanks!





