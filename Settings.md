Your Settings are very important to making this overlay work in the first place.

```json
{
	"universalName": "NAME",
	"twitch": "CHANNEL NAME",
	"youtube": "CHANNEL ID",
	"platform": "twitch",
	"useChat": true,
	"useOtherEmotes": true,

	"processTitle" : "ChatPlaysOverlay",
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

	"enabledPlugins": ["./plugins/rainbowMessages.js"],
	"disabledPlugins": []
}
```

# Main Settings
* `universalName`; Universal name used in place of Channel Name in certain areas, such as the WinXP theme.
* `twitch`; Controls which channel the app will hook into and watch for messages.
  * However, this does not allow the bot to do anything other than see messages. It will not moderate or send messages in chat.
* `youtube`; Your Channel ID, Use this article to [get it](https://support.google.com/youtube/answer/3250431?hl=en).
* `platform`; Uses "TWITCH", "YOUTUBE" or "BOTH", it's straight forward. If you stream on Twitch, use TWITCH, if you stream on both, use BOTH.
* `useChat`; Creates a Headless version of the application, that removes all features of Chat and uses commands only.
* `useOtherEmotes`; Uses emotes such as BTTV and others that may be implemented.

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