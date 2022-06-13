Inhibitors are essentially functions that you can attach to commands. If a command then gets executed by a user, before your command listener gets ran (your `run` function in a command constructor), every attached inhibitor gets ran and if one returns `false`, your command listener will **not** get executed. Possible use cases for this include e.g. owner-only commands, which will also be described in the examples below.

## Creating Inhibitors

Creating inhibitors is very similar to creating commands and events. Call the `Inhibitor` constructor and export the resulting object. You'll again have to do this in a file that is inside the `dirs.inhibitors` option you specified when creating a `IubusClient`. This constructor takes a single object parameter with 2 options: 

### InhibitorOptions
- `name` - `string`: The name of this Inhibitor that can be used as a reference for attaching it to commands
- `run` - `(interaction: CommandInteraction) => boolean`: The function that gets run and determines whether or not to inhibit further command processing. If this function returns `false`, the command listener will not be ran. If this returns `true`, run the command as usual. Note: Returning nothing will still result in the command *not* being inhibited. To avoid confusion it is **strongly** recommended you always explicitly return a boolean. If you're using TypeScript, it will force you to do so.

### Example
A simple inhibitor that only allows the bot owner to specific commands:
```ts
// inside a file like `src/inhibitors/botOwnerOnly.ts`
import { Inhibitor } from "iubus";

export default new Inhibitor({
	name: "botOwnerOnly",
	run(interaction) {
		if (interaction.user.id !== "SOME_USER_ID") {
			interaction.reply("Sorry, you're not cool enough.");
			return false;
		}

		return true;
	},
});
```

## Attaching Inhibitors to Commands
To attach inhibitors to a command, simply pass them into the `inhibitors` field as an array when creating a command. In this array you can either put strings with the name of inhibitors or pass them with a direct reference. 

### Example
To continue the example from above, here's how you would attach the `botOwnerOnly` inhibitor to a command.
```ts
import { ChatInputCommand } from "iubus";

export default new ChatInputCommand({
	name: "do-secret-things",
	description: "Very secret command only usable by the owner",
	inhibitors: ["botOwnerOnly"],
	run(interaction) {
		doSomeTopSecretShenanigans();
	},
});
```
If you wanted to, you could also pass the inhibitor by direct reference by importing it (e.g. with `import botOwnerOnly from "../inhibitors/botOwnerOnly.js"`) and then adding that to the array: `inhibitors: [botOwnerOnly]`.