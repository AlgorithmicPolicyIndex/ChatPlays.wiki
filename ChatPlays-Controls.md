Creating controls allows you to one, allow chat to interact with your game and lets you define what controls chat can use.

# Keyboard
Keyboard controls are your main interaction with the game.
Control files included with the code will give you a base to work with.

However, this is all you will need.
```ts
const { Key } = require("@nut-tree-fork/nut-js");
const { getControls } = require("../ControlHandler");
const Controls = {...};
module.exports = {
	name: "game name",
	execute: async (message: string) => {
		if (Object.keys(Controls).includes(message)) {
			const control = Object.keys(Controls);
			getControls(Controls[control[control.indexOf(message)] as keyof typeof Controls]);
		}
	},
	controls: [ Controls ]
};
```

The `Controls` variable will use 2 different inputs.  
`{ Key: , Amt: }`  
## Key
Key, is the key that is pressed. Using `import { Key } from "@nut-tree-fork/nut-js";` will allow you to just input `Key.A` or `Key.LeftControl`.
## Amt
Amt, is the time delay before the key is released. Or simply put, the length the key is held. However, this has a special thing.  
If you put 500 or 1000, even 60000, the key will be held for that time in miliseconds.  
**But,** if you decided to put `Amt: -1` it will hold the key forever until specifically told to let go. Check [Misc](#Misc) for more info.

So it would look like;  
```ts
const Controls = {
   walk: { Key: Key.W, Amt: 500 } // Will walk forward for half a second.
};
```

# Mouse
The Mouse is very similar to the keyboard, expect for the fact that we do not use a "key".
The mouse input will be a Direction, or "Dir" and Amt is not time, but is pixel values.  
Using the keywords `"up", "down", "left", "right", "sup", "sdown", "lclick", "rclick", "toggleRClick"`

```ts
const Controls = {
   lookUp: { Dir: "up", Amt: 500 } // Aims up 500 pixels
   aim: { Dir: "toggleRClick", Amt: 0 } // Toggles rightclick
   scrollUp: { Dir: "sup", Amt: 500 } // Scrolls up however much 500 is. lmao.
};
```
# Misc
## Stop
**This is the important thing for Keyboard at least.**  
`stop: { amt: 0 }` This will very quickly release **ALL** currently held keys.

## Custom Controls and functions
You may be thinking, what else could I do with controls?  
Say you're playing Helldivers 2 and you want chat to run stratagems.  
Don't worry, you can do that!.

By writing a separate list of controls, such as the stratagem codes;  
![image](https://github.com/AlgorithmicPolicyIndex/ChatPlays/assets/60835424/060b2452-9817-4c5d-8330-961b736f8489)  
You can write a function that handles all these custom controls and codes.
```ts
async function StratagemHandler(sequence: string) {
	const sseq = sequence.split("");
	const keys = [];
	for (let i = 0; i < sseq.length; i++) {
		switch (sseq[i]) {
		case "i":
			keys.push(Key.W);
			continue;
		case "k":
			keys.push(Key.S);
			continue;
		case "j":
			keys.push(Key.A);
			continue;
		case "l":
			keys.push(Key.D);
			continue;
		}
	}

	keyboard.pressKey(Key.LeftControl);
	for (const key of keys) {
		console.log(key);
		await delay(50);
		keyboard.pressKey(key);
		await delay(50);
		keyboard.releaseKey(key);
		await delay(100);
	}
	keyboard.releaseKey(Key.LeftControl);
}
```  
Then all you need is to change your `execute:` code
```ts
execute: async (message: string) => {
// Main Control Code
   if (Object.keys(Controls).includes(message.toLowerCase())) {
      const control = Object.keys(Controls);
      getControls(Controls[control[control.indexOf(message.toLowerCase())] as keyof typeof Controls]);
   }
// Stratagem Code
   if (Object.keys(Stratagems).includes(message.toLowerCase())) {
      const stratagem = Object.keys(Stratagems);
      StratagemHandler(Stratagems[stratagem[stratagem.indexOf(message.toLowerCase())] as keyof typeof Stratagems]);
   }
},
```
