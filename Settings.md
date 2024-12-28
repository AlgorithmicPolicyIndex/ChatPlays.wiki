Your Settings are very important to making this overlay work in the first place.

```json
{
        "universalName": "Name",
        "twitch": "Channel Name",
        "userId": "Auto Set",
        "youtube": "Channel ID",
        "platform": "Twitch | Youtube | BOTH",
        "useChat": true,
        "useOtherEmotes": true,
        "usePopupEvents": false,
        "OBSURL": "ws://(localhost or IP):(PORT)",
        "OBSPASS": "password",
        "monitor": 1,
        "popupW": 400,
        "popupH": 112,
        "processTitle": "ChatPlaysOverlay",
        "width": 650,
        "height": 959,
        "maxblobs": 10,
        "maxhistory": 5,
        "maxWitdh": 850,
        "maxHeight": 1159,
        "minWidth": 450,
        "minHeight": 759,
        "discordRPC": false,
        "RPCClientID": "",
        "details": "",
        "state": "",
        "LargeImage": "",
        "LargeText": "",
        "SmallImage": "",
        "SmallText": "",
        "enabledPlugins": [],
        "disabledPlugins": [
                "./plugins/rainbowMessages.js"
        ]
}
```

# Main Settings
* `universalName`; Universal name used in place of Channel Name in certain areas, such as the WinXP theme.
* `twitch`; Controls which channel the app will hook into and watch for messages.
  * `userId`; Auto set during Twitch BTTV emote search. Requires you to type into your own chat, after that it is saved.
* `youtube`; Your Channel ID, Use this article to [get it](https://support.google.com/youtube/answer/3250431?hl=en).
* `platform`; Uses "TWITCH", "YOUTUBE" or "BOTH", it's straight forward. If you stream on Twitch, use TWITCH, if you stream on both, use BOTH.
* `useChat`; Creates a Headless version of the application, that removes all features of Chat and uses commands only.
* `useOtherEmotes`; Uses emotes such as BTTV and others that may be implemented.
* `usePopupEvents`; Allows the Electron app to create windows during the Twitch Subscription Event.
  * This will create new windows that are automatically create OBS Sources to track them. They are created in a grid, but in OBS they are positioned randomly.  
![image](https://github.com/user-attachments/assets/040f979e-51fe-4046-bed1-9b85dcc86561)  
* `OBSURL`; The URL set inside OBS WebSocket.
  * You can find your URL in OBS under `Tools --> OBS WebSocket Server Settings --> Show Connect Info`.
  * Make sure to Enabled the WebSocket Server, set your port, if OBS is on the same computer as your OBS, you can use `localhost:port`
  * Password is technically not required, but I'd prefer to use it.
  * Ex: `ws://localhost:4873` or `ws://192.168.1.155:8372`
* `Monitor`; This is your monitor index. Say you have 2 monitors, and you want your OBS popups to be on your 2nd monitor, 1 will select the second index in the displays array. 0 will be your main monitor. This is applicable to say 5 monitors, 4 will be your last, fifth monitor.
* `popup w | h`; These are the height of your popup window, The default values here are the ones I tested with for my resolutions.


# Chat Settings
* `Width and Height`; These will set your window size, to match the selection of screen you use for chat.
  * `Max and Min`; These are the values I believe is the best range of sizes. 
* `maxblobs`; Defines how many User Blobs can be seen in the window before deleted old ones.
* `processTitle`; The title of which the App will be changed to when launched, to make sure it matches your OBS scene.
* `maxhistory`; Defines how many messages are stored in one User blob before creating a new one.

# Discord RPC
* `discordRPC`; Allow discord RPC code to run to set a custom playing status on Discord.
* `RPCClientID`; The ID of the client you used. Find on [Discord Dev Portal](https://discord.com/developers/applications)
* `details`; The top text.
* `state`; The bottom text.  
These can be found inside the "/rich-presence/assets" of your client on the Discord Dev Portal.  
* `LargeImage`; The key of the large image you want
* `LargeText`; The text to show when large image is hovered over
* `SmallImage`; The key of the small image you want
* `SmallText`; The text to shown when small image is hovered over

# Plugins
* `enabledPlugins`; these are the default enabled plugins when starting the app.
* `disabledPlugins`; the list of plugins that can be enabled.