# Table of Contents

- [Introduction](#introduction)
- [Prerequisites](#prerequisites)
- [Discord server](#discord-server)
- [Windows installation](#windows-installation)
  * [Installing Python](#installing-python)
  * [Installing discord.py and requests](#installing-discordpy-and-requests)
  * [Downloading the bot](#downloading-the-bot)
  * [Configuration](#configuration)
  * [Running the bot](#running-the-bot)
- [Linux installation](#linux-installation)
  * [Installing required packages](#installing-required-packages)
  * [Downloading the bot](#downloading-the-bot-1)
  * [Configuration](#configuration-1)
  * [Running the bot](#running-the-bot-1)
- [Making the bot a server admin](#making-the-bot-a-server-admin)
- [Troubleshooting](#troubleshooting)
  * [Bot doesn't connect to Discord](#bot-doesnt-connect-to-discord)
  * [Bot doesn't join RoR server](#bot-doesnt-join-ror-server)
  * [Other errors](#other-errors)

# Introduction

This page will guide you though the setup of the Rigs of Rods multiplayer bot. 
This tutorial assumes you have a RoRNet 2.43+ server already setup and running. If not, see the [Multiplayer server setup page](https://docs.rigsofrods.org/gameplay/multiplayer-server-setup/).

# Prerequisites

- Windows or Linux system (e.g. Arch Linux)
- RoRNet 2.43 multiplayer server 
- Python 3.7 or higher
- discord.py 1.7.3, requests
- Discord server
- A brain, basic computer knowledge, and some patience

# Discord server 

To provide server output and control, the bot connects to an Discord server via a Discord Bot. You can create your own server [(How do I create a server)](https://support.discord.com/hc/en-us/articles/204849977-How-do-I-create-a-server-) and a Bot [(Creating a Bot Account)](https://discordpy.readthedocs.io/en/stable/discord.html) or use already existing ones.

This will be discussed further in the configuration section. 

# Windows installation

## Installing Python

First, Download the latest version of Python (3.9.4) for your OS type (64-bit or 32-bit):

[64-bit](https://www.python.org/ftp/python/3.9.4/python-3.9.4-amd64.exe)

[32-bit](https://www.python.org/ftp/python/3.9.4/python-3.9.4.exe)

Once downloaded, double-click to run the setup. Enable Add Python 3.9 to PATH and click Install Now.

![python1](https://i.imgur.com/xIYOhXr.png)

The installation of Python will begin. Once finished, click Close.

![python2](https://i.imgur.com/sxUGmxS.png)

Python has been installed. 

## Installing discord.py and requests

Open Command Prompt, type `py -3 -m pip install -U discord.py` and hit Enter:

![discord](https://i.imgur.com/ZsU2EIZ.png)

discord.py has been installed. Then type `py -3 -m pip install -U requests` and hit Enter to install requests.

You may now close the Command Prompt window. 

## Downloading the bot 

Download the latest master branch zip from the [GitHub](https://github.com/tritonas00/RoRServerBot/archive/refs/heads/master.zip) page. 

Extract the zip into a new directory that's easy to access, preferably in the same folder as your server files:

![bot](https://i.imgur.com/T7uuA2z.png)

## Configuration

To setup the bot's configuration, see the [Configuration](https://github.com/tritonas00/RoRServerBot/wiki/Configuration) page. Once you're done configuring, return to this page to run the bot.

## Running the bot 

Finally, to start the bot, double-click `start_bot.bat`.  

If you get a Windows SmartScreen warning, click More info then Run anyway:

![smart](https://i.imgur.com/gbstlwR.png)

If everything has been setup correctly, after a few seconds the bot should connect to Discord and join the server!

![connect](https://i.imgur.com/O6B9TIe.png)

![connect](https://i.imgur.com/UkWtwYv.png)

# Linux installation

For this tutorial I will assume you're running Arch Linux.

## Installing required packages

Install the required packages: 
```
sudo pacman -S git python python-pip
pip install discord.py==1.7.3
pip install requests
````

## Downloading the bot 

Get the master branch: 
```
git clone https://github.com/tritonas00/RoRServerBot
cd RoRServerBot
```

## Configuration

To setup the bot's configuration, see the [Configuration](https://github.com/tritonas00/RoRServerBot/wiki/Configuration) page. Once you're done configuring, return to this page to run the bot.

## Running the bot 

Finally run the bot:

```
python -B services_start.py
```

The `-B` is important as it prevents the bot directory from being cluttered by `.pyc` files.

If everything has been setup correctly, after a few seconds the bot should connect to Discord and join the server!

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

## Bot doesn't connect to Discord

If the bot fails to connect to Discord, check your configuration's Discordclient section and discord channel ID. 

## Bot doesn't join RoR server 

If the bot fails to connect to your RoR server, check the info in your configuration's RoRclient section. To test the same settings in-game, click `Multiplayer` -> `Direct IP`. and try connecting yourself using the same settings.

## Other errors

If you receive an error not listed here, please create a thread in [the correct support subforum](https://forum.rigsofrods.org/forums/webservices-support.9/) or join  [our Discord server](https://discord.gg/rigsofrods) and describe your issue in the #support channel. Thanks!





