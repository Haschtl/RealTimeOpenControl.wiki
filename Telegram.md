## 1. Create Telegram-Bot

- Telegram must be installed on Smartphone/PC,...
- Go to the following page with the terminal device: [https://telegram.me/BotFather](https://telegram.me/BotFather)
- Click on 'SEND MESSAGE' (Telegram should open and create a new contact 'BotFather')
- Create a new bot with the command '/newbot
- Enter a name for the bot
- Enter a username for the bot
- You will receive a token which has to be entered in RTOC (looks like this: 123456789:AABBAABB66AA11_uGG22GH44AA55_3)

## 2. Connect Bot to RTOC

### GUI

- Open RTOC
- Open the 'File' menu in the menu bar.
- Click under 'Telegram-Bot' on 'Telegram-Token'.
- Enter the token
- Click on 'Activate' in the same menu
- Send the bot a message to test the connection. (Buttons should appear)

### Modifying config.json:

- Enter the token at key 'telegram_token'
- Set 'telegram_bot' to `true`

The telegram bot is set up. 

## Telegram-GUIDE

The Telegram-Bot is kept very simple. The operation takes place via menus:

## Mainmenu

- Set Event Notification
- signals
- devices 
- Latest values

### Set Event Notification

Telegram-Notifications can be received from the RTOC-server if events occur.
The notification level can be set here. (Averages, Warnings, Errors)

### Signals

Contains a list of all signals. Clicking on a signal sends the bot a plot as an image, as well as the current number of readings, the duration and sample rate.

- Delete signals: Deletes all signals.
- Change recording length: Change the recording length of the server.

### Devices

Contains a list of all devices/plugins found on the RTOc server (see submenu: Device).

#### Device

- Start/stop device
- Functions: List of all device functions. Execute by click
- Parameters: List of all device parameters: Edit by click

### Latest values

Displays the most current measured value of each signal.