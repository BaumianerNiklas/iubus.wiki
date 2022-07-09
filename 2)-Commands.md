Commands are at the heart of iubus, and the framework tries make handling slash commands as simple as possible.

## Creating & Responding to Slash Commands
To create a command, all you have to do is call a class constructor and export the resulting object. There are 3 different command classes you can use for this, depending on which type of command you want: 
- `ChatInputCommand` for regular slash commands (DAPI: CHAT_INPUT, application command type 1)
- `UserContextMenuCommand` for user context menu commands (DAPI: USER, application command type 2)
- `MessageContextMenuCommand` for message context menu commands (DAPI: MESSAGE, application command type 3)


 You have to do this inside any file inside the `dirs.commands` directory you specified when initializing your `IubusClient` (see the [[Setup|1) Setup]] page). This file can be nested deeply in as many subfolders as you want to. It also doesn't matter *how* you export the command, so you can use either named or default exports. It's even possible to export multiple commands per file, though it's usually recommended to keep one file per command. 

### Examples
A simple command that doubles the users input and has some German localizations:
```ts
import { ChatInputCommand } from "iubus";

export default new ChatInputCommand({
	name: "double",
	nameLocalizations: {
		de: "verdoppeln",
	},
	description: "Doubles a number",
	descriptionLocalizations: {
		de: "Verdoppelt eine Zahl",
	},
	options: [
		{
			type: ApplicationCommandOptionType.Number,
			name: "num",
			nameLocalizations: {
				de: "zahl",
			},
			description: "The number to double",
			descriptionLocalizations: {
				de: "Die Zahl, die verdoppelt werden soll",
			},
			required: true,
		},
	],
	run(interaction) {
		const result = interaction.options.getNumber("num", true) * 2;
		interaction.reply({ content: result.toString() });
	},
});

```
A command that tells you the username and ID of a user, that doesn't work in DMs and by default is only usable by members with kick or ban permissions:
```ts
import { UserContextMenuCommand } from "iubus";
import { PermissionFlagsBits } from "discord.js";

export const command = new UserContextMenuCommand({
	name: "Get Info",
	dmPermission: false,
	defaultMemberPermissions: PermissionFlagsBits.KickMembers | PermissionFlagsBits.BanMembers,
	run(interaction) {
		const { targetUser } = interaction;
		interaction.reply({ ephemeral: true, content: `Username: ${targetUser.tag}, ID: ${targetUser.id}` });
	},
});
```

### Command Options
The structure of the data you can pass into the command constructors can roughly be broken up into two parts:
1. The raw application command data that describes the command and gets sent to the Discord API. See [DAPI docs](https://discord.com/developers/docs/interactions/application-commands#create-global-application-command) for more details. Some things to note:
    - properties are camelCased, not snake_cased
    - `type` does not need to be set, as Iubus handles that automatically with its 3 different classes
    - `default_permission` ("permissions v1") can't be set with Iubus, as that is deprecated in favor of `default_member_permissions` and `dm_permission` ("permissions v2"), which Iubus implements
2. "functional" properties that are handled by Iubus:
    - `run?` - `function`: This method gets called when the command is executed. The interaction gets passed as the single parameter. The type of this parameter is `ChatInputCommandInteraction`, `UserContextMenuCommandInteraction`, or `MessageContextMenuCommandInteraction`, depending on the command type.
    - `inhibitors?` - `Array<string | Inhibitor>`: The inhibitors that should possibly inhibit the `run` method from getting called, see the [[Inhibitors|4) Inhibitors]] section.
    - `dontDeployGlobally?` - `boolean`: If `true`, stop this command from being deployed globally. Useful for e.g. owner-only or test commands.
    - `autocomplete?` - `(interaction: AutocompleteInteraction) => unknown` - A method that gets called when an `AutocompleteInteraction` is received on one of the options of the command. See "Autocomplete" section below. (Chat Input only)
    - `subcommands?` - `Record<string, SubcommandMethod | SubcommandGroup>`: An object resembling your subcommand structure for modularizing subcommands. See "Subcommands" section below. (Chat Input only)

## Autocomplete
Iubus also provides a very comfortable way of dealing with autocomplete options. Simply provide a method called `autocomplete` when creating a `ChatInputCommand`. This method now gets called whenever an `AutocompleteInteraction` is received on one of the options of the command, i.e. when a user is currently in the process of selecting an option. See [DAPI Docs](https://discord.com/developers/docs/interactions/application-commands#autocomplete) and the [discord.js guide](https://discordjs.guide/interactions/autocomplete.html#sending-results) for more info on how autocomplete options work and how to handle them. Note that the `autocomplete` method gets called for any autocomplete option on the command, so you will have to distinguish different autocomplete options yourself if you have multiple on one command.

Example with Iubus - a simplified tag command: 
```ts
import { ApplicationCommandOptionType } from "discord.js";
import { ChatInputCommand } from "iubus";

export default new ChatInputCommand({
	name: "tag",
	description: "Search for a tag",
	options: [
		{
			type: ApplicationCommandOptionType.String,
			name: "query",
			description: "The tag to search for",
			autocomplete: true,
			required: true,
		},
	],
	async autocomplete(interaction) {
		const focused = interaction.options.getFocused().toString().toLowerCase();
		const matching = await getMatchingTagsFromSomeArbitraryDatabase(focused);
		const response = matching.map((match) => {
			return { value: match, name: match };
		});
		interaction.respond(response);
	},
	async run(interaction) {
		const query = interaction.options.getString("query", true);
		const tag = await getTagContentFromSomeArbitraryDatabase(query);

		if (!tag) return interaction.reply(`No tag called ${tag} found :(`);
		return interaction.reply(tag);
	},
});
```

## Subcommands
To make it less tedious to work with subcommands, Iubus also provides an abstraction over handling them (so you don't have to do `if (subcommand === "add") { ... } else if (subcommand === "delete) { ... }` and so on in your run function!). To do this, add an `subcommands` field to the object you pass into the `ChatInputCommand` constructor. This field is an object that mimicks the structure of your application command options/subcommands. The keys are the names of the option and the values either methods if it's a subcommand or another object with matching keys and method values if it's a subcommand group. Then, if a subcommand is executed by a user, the matching method gets called. The method is similar to the base `run` method in that it takes a `ChatInputCommandInteraction` as a parameter. Note that the `run` method still gets called for every single invokation of the command, regardless of which options gets chosen. In this case it is recommendable to just leave the `run` method out and only use the `subcommands` methods (as the base command gets disabled anyway when you have subcommands).

This is quite hard to explain in words so let's take a look at an example:

Say your subcommand structure is this:
```
command
|
|__subgroup
   |__subgroup-cmd-1
   |__subgroup-cmd-2
|
|__ subcommand
```
Then your Iubus command might look like this:
```ts
export default new ChatInputCommand({
	name: "command",
	description: "Subcommand example",
	options: [
		{
			type: ApplicationCommandOptionType.SubcommandGroup,
			name: "subgroup",
			description: "The subcommand group",
			options: [
				{
					type: ApplicationCommandOptionType.Subcommand,
					name: "subgroup-cmd-1",
					description: "First command of the subcommand group",
				},
				{
					type: ApplicationCommandOptionType.Subcommand,
					name: "subgroup-cmd-2",
					description: "Second command of the subcommand group",
				},
			],
		},
		{
			type: ApplicationCommandOptionType.Subcommand,
			name: "subcommand",
			description: "A subcommand outside of the subcommand group",
		},
	],
	subcommands: {
		subgroup: {
			"subgroup-cmd-1": (interaction) => {
				// handle 'subgroup-cmd-1' ...
			},
			"subgroup-cmd-2": (interaction) => {
				// handle 'subgroup-cmd-2'... 
			},
		},
		subcommand: (interaction) => {
		        // handle 'subcommand'...
		},
	},
});
```
Now, say a user invokes the subcommand 'subgroup-cmd-2'. In this case, the method corresponding to that subcommand will get called (`subcommands["subgroup"]["subgroup-cmd-2"]`). 

## Deploying Commands

There are 2 different ways of deploying your commands to the Discord API with Iubus: Do it manually or let Iubus handle it automatically when there are changes.

### Manual Deployment
Iubus provides a `deployCommands()` function that takes a single object parameter which contains information about how and where the commands should be deployed. This paramter is of type `DeployOptions` (see below) but has an additional required string field `commandDir`. This field lets Iubus know where your command files live and behaves exactly the same as the `dirs.commands` option in `IubusClientOptions`.

It is **strongly** recommended you do **NOT** run this function every time your bot starts (i.e. in your index/entry file like `index.ts`) because that will just lead to you getting ratelimited. Instead, create another file/script (like `deployCommands.ts`) and call the function there. Now, any time you make changes to your command data (data that actually gets sent to the API like name, description, permissions, and localizations, NOT the run function etc.), run this new script in order to update the commands on the Discord API.

**Example:**
```ts
// In a file like `deployCommands.ts`
import { deployCommands } from "iubus";

deployCommands({
	token: "YOUR_VERY_LONG_BOT_TOKEN",
	applicationId: "YOUR_APPLICATION_ID",
	deployGlobally: true,
	commandDir: "./dist/commands",
});
```

### Automatic Deployment
The second way is to let Iubus automatically handle deploying your commands. In this cases, every time you start your bot, Iubus will see if there are changes to your command data, and, if there are, re-deploy the commands to the API. 

To set this up, you'll have to add a `deploy` field to your options when instantiating your `IubusClient`. This field has the exact same options as `DeployOptions` plus a boolean `deployOnChange` option that determines if Iubus should automatically deploy commands. If that option is not set or `false`, the `deploy` option in `IubusClientOptions` does practically nothing. 

**Example:**
```ts 
// In your entry file, like `index.ts`
import { IubusClient } from "iubus";

const client = new IubusClient({
    /* your other client options ... */
    deploy: {
        token: "YOUR_TOKEN",
        applicationId: "YOUR_APPLICATION_ID",
        guildId: "YOUR_GUILD_ID",
        deployGlobally: true,
        deployOnChange: true, 
    }
});

client.login("YOUR_TOKEN");
```

Now, if there's this comfortable option to just let Iubus handle the deployment automatically, why should I even bother doing it manually? Well, if you're confident, probably none. However, with automatic deployment you don't get to see when Iubus deploys again. This should of course only happen when you change your command data, but it can be easy to forget that there are still requests sent out to the Discord API. There may be features in the future to listen to when Iubus re-deploys or even customize the behaviour, making it more transparent. For now though, if you're going the route of automatic deployment, you should always keep in mind that Iubus still makes requests to the API when you change your command data. ~~Plus there's always the possibility I screwed up the change detection and Iubus re-deploys every time you start your bot~~, though that shouldn't be the case according to my testing :'D

**WARNING**: Iubus currently ALWAYS redeploys commands, whether or not their data has actually changed. I __believe__ this is because Iubus already implements application command localizations and sends that data to the API. However, as localizations are still in beta, Discord does not fill these fields when fetching commands from the API. For the change detection to work, Iubus fetches the remote commands and transforms the local commands to the same format to compare them, which is now faulty as local commands have extra fields the remotes ones do not.

### DeployOptions
- `token` - `string`: The token of your bot
- `applicationId` - `string`: The application ID of your bot
- `deployGlobally?` - `boolean` (default `false`): Whether to deploy the commands globally
- `guildId?` - `string`: The ID of the guild to deploy to. Required if `deployGlobally` is unset or `false`, ignored otherwise.

