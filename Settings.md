Your Settings are very important to making this overlay work in the first place.

```json
{
	"streamer": "algorithmicpolicyindex",
	"processTitle" : "ChatPlaysCMD",
	"usingBunJs": false,

	"width": 555,
	"height": 1025,
	"maxblobs": 10,
	"maxhistory": 5,

	"username": "#c678dd",
	"moderator": "#0184bc",
	"broadcaster": "#e06c75",
	"ping": "#e5c07b",
	"channel": "#0997b3",
	"message": "#fafafa",
	"currentGame": "#c18401",
	"bracket": "#dcdfe4",

	"discordRPC": false,
	"RPCClientID": "",
	"details": "",
	"state": "",
	"LargeImage": "",
	"LargeText": "",
	"SmallImage": "",
	"SmallText": ""
}
```

# Main Settings
* `Streamer`; Controls which channel the app will hook into and watch for messages.
  * However, this does not allow the bot to do anything other than see messages. It will not moderate or send messages in chat.
* `processTitle`; The title of which the App will be changed to when launched, to make sure it matches your OBS scene.
* `usingBunJs`; This will allow the use of [Bun.JS](bun.sh) functions **NEED TO IMPLEMENT FIRST.**

# Chat Settings
* `Width and Height`; These will set your window size, to match the selection of screen you use for chat.
* `maxblobs`; Defines how many User Blobs can be seen in the window before deleted old ones.
* `maxhistory`; Defines how many messages are stored in one User blob before creating a new one.

# Chat Colors
Defines what colors are used for specific elements of the app.  
**note**, inside the [style.css](https://github.com/AlgorithmicPolicyIndex/ChatPlays/blob/main/frontend/style.css) you can edit more colors and options.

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