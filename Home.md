**Welcome to the Iubus wiki!**

Iubus is an intuitive framework on top of discord.js v14 for easily managing slash commands (and client events!). It is designed to get out of your way, by reducing boilerplate and making the process of both the initial setup and command creation, response, and deployment as simple as possible.

## Quick start 

In your entry file: 
```ts
import { Client } from "discord.js";
import { Iubus } from "iubus";

const client = new Client({ /* ... */ });

new Iubus({
    commandDir: "./dist/commands/",
    eventDir: "./dist/events",
}).init(client);

client.login("YOUR_TOKEN");
```

Then, in a command file (inside `commandDir`):
```ts
import { ApplicationCommandOptionType, ChatInputCommandInteraction } from "discord.js";
import { Command } from "iubus";

export default new Command({
    name: "echo", 
    description: "Echo back your text",
    options: {
        type: ApplicationCommandOptionType.String,
        name: "text",
        description: "The text to echo back",
        required: true,
    },
    run(interaction: ChatInputCommandInteraction) {
        const text = interaction.getString("text", true);
        interaction.reply({ content: text });
    },
});
```

Then, for deploying commands to discord, in another file:
```ts
import { deployCommands } from "iubus";

deployCommands({
    token: "YOUR_TOKEN",
    applicationId: "YOUR_APPLICATION_ID",
    commandDir: "./dist/commands/",
    deployGlobally: true, // defaults to false
    guildId: "YOUR_GUILD_ID", // the guild to deploy to. Will be ignored if deployGlobally is set to true
});

```
