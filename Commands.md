# BRB | `!brb`
This will activate an element to be visible, based on how the current set theme handles their BRB element CSS.
```ts
function brbHandler() {
	let x = document.getElementById("brb");
	if (brb) {
		brb = false;
		return x.setAttribute("class", "");
	}

	brb = true;
	return x.setAttribute("class", "vis");
}
```

# Enabler | `!plugin ./plugins/rainbowMessages.js` (Looking into make this only require the name of the plugin, instead of the relative path.)
This command will disable and enable plugins.  
If the plugin is disabled, it will automatically enabled it. This also does the opposite, if the plugin is enabled, it will disable it.

# List | `!list`
This will post the current plugins and their status in the Chat of the APP and the console itself.
![image](https://github.com/user-attachments/assets/5bade337-88a6-4419-8d35-03861b7b847d)

# Reset | `!reset`
This command will reset the current active and selected game to be blank. Disabling the ChatPlays Game code and stopping chat from making inputs.

# Set | `!set hd2`
If the inputted game matches a name in the Games folder, it will select the game. This will allow chat to be able start the ChatPlays Game code.

# Start | Streamer: `!start hd2` | Chatter: `!start`
This command will start and activate the ChatPlays Game code.  
Chatters have a 1 in 100 chance to be able to start the code for 30 seconds. This requires a game to be set.  
Feel free to change the duration (will be looking into making the duration based on the game, so HD2 could have 10 seconds, while THCOTW had 50 seconds)

# Test Subscription | `!testsub User1 User2` | TWITCH ONLY
This will test the subscription event, one user will do a user subbing, 2 users will be user1 gifting user2 a sub.

# Theme | `!theme winxp`
This will change the current selected theme.  
This requires the theme to have a INIT function that removes unneeded elements and adds elements they need for their custom theme.  
**Check [WinXp](https://github.com/AlgorithmicPolicyIndex/ChatPlays/blob/main/frontend/theme/winxp/winxp.js) as an example**

# Voice | Streamer: `!voice` | Chatter: `!voice (message)`
The streamer can enable the voice, if already disabled, they can disable it.  
Same as the ChatPlay Game Code, Chat has a 1 in 100 chance to active the Voice code for 30 seconds.  
However, this does require the game file to have a voice key active.