The chat Overlay consists of 3 main things.  
Messages, User differentiation, and Chat Plays.  
![image](https://github.com/AlgorithmicPolicyIndex/ChatPlays/assets/60835424/a257bdf1-fe7e-4db6-9528-91e98529ba73)

# User Blob
The Display name of viewers in chat will be displayed in a purple color, while mods and broadcaster are Blue and Red as shown above.

Messages consists of the User name, Channel and the message itself.  
It also has the ability to have a message history, that stops the User blob from being spammed.
![image](https://github.com/AlgorithmicPolicyIndex/ChatPlays/assets/60835424/6395ee9b-90cc-4fd5-aca8-becac9260e4b)  

# Chat Plays (Chaos mode)
it defaults to Offline.  
![image](https://github.com/AlgorithmicPolicyIndex/ChatPlays/assets/60835424/43f8699d-d3f6-47f8-8ef5-87bcd565db10)  
Note: I am thinking on maybe looking into creating a hook that pulls your Game category and if the controls already exists, it'll auto set.

## Controls
`!theme (theme name)` will allow you to change your theme on the fly, HOWEVER, this will delete all messages and start fresh.  
^ If you restart while streaming on YouTube, ALL previous messages will be loaded in. (looking into fixing this.)  
This command is also requires the Theme folder, .JS and .CSS files to all have the same name and LOWERCASE, otherwise it will not work.

Using `!set (game)` will allow you to set your game.  
![image](https://github.com/AlgorithmicPolicyIndex/ChatPlays/assets/60835424/5b432f94-2780-4581-973c-817ed8734ecb)

If the broadcaster uses `!start (game)` will auto start the game controls regardless if it was originally set or not.  
However, viewers only need `!start` with the game set, where users who use !start have a 1/100 chance to start the chaos. (*unless you change the chances*)  

`!reset` allow you to disable the active game and disable ChatPlays code and set it to Offline again.  
`!brb` is a small thing that overlays "Be Right Back" over the chat.  
![image](https://github.com/AlgorithmicPolicyIndex/ChatPlays/assets/60835424/05a1f1cd-bd77-45f5-a357-9fc522c18641)

*I am looking into making notifications, such as follower, subscriber, etc.*

## Customization
ALL settings are inside your theme specific JSON now!  
You can the default and WinXP themes inside the Frontend folder, with their own specific .CSS files!  
This is the [default .CSS](https://github.com/AlgorithmicPolicyIndex/ChatPlays/blob/main/frontend/theme/default/default.css)
```css
:root {
	--font-family: 'Cascadia Code NF';
	--list-font-size: 17px;
	
	--message-font-size: 17px;
	--message-color: #fafafa;
	--channel-font-size: 15px;
	--channel-color: #0997b3;
	--curgame-font-size: 23px;
	--curgame-color: #e45649;
	--curgame-active-color: #c18401;
	--bracket-color: #5f5f5f;
	--background-color: #282c34;
	--ping-color: #e5c07b;

	--broadcaster-color: #e06c75;
	--moderator-color: #0184bc;
	--chatter-color: #c678dd;

	--notifications-font-size: 30px;
	--notifications-color: #e45649;
	--notifications-bg-1: #383a42;
	--notifications-bg-2: #535763;
}
/* There are more specific controls for different elements. If you believe it doesn't look good with your stream resolution. */
```