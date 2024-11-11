The chat Overlay consists of 3 main things.  
Messages, User differentiation, and Chat Plays.  
*Yes I forgot I had Plugin rainbowMessages enabled.*  
![image](https://github.com/user-attachments/assets/58c52d99-c678-472e-be07-d1a6d0d83381)

# User Blob
The Display name of viewers in chat will be displayed in a purple color, while mods and broadcaster are Blue and Red as shown above.

Messages consists of the User name, Platform and the message itself.  
It also has the ability to have a message history, that stops the User blob from being spammed.  
![image](https://github.com/user-attachments/assets/105b7116-cda4-48e0-a71c-c031157137e6)

# Chat Plays (Chaos mode)
it defaults to Offline.  
![image](https://github.com/AlgorithmicPolicyIndex/ChatPlays/assets/60835424/43f8699d-d3f6-47f8-8ef5-87bcd565db10)  
Note: I am thinking on maybe looking into creating a hook that pulls your Game category and if the controls already exists, it'll auto set.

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