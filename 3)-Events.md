Iubus can also handle client events for you in a simple way similar to how it handles commands. To listen to a client event, simply create a new `Event` and export it inside a file of the `dirs.events` directory you specified when creating your `IubusClient`. The `Event` constructor takes a single object parameter with the following options: 

### EventOptions
- `name` - `string`: The name/key of the event. Has to be a valid event name, see [discord.js Client docs](https://discord.js.org/#/docs/discord.js/main/class/Client) for all available events.
- `once?` - `boolean`: Whether to only run the listener on the. If `true`, attaches the listener to to the client via `Client#once`, otherwise does so with `Client#on`. Defaults to `false`.
- `run` - `function`: The listener that should get ran when the event fires. This method gets passed different parameters depending on which event is specified by `name`. These parameters can also be seen in the [discord.js Client docs](https://discord.js.org/#/docs/discord.js/main/class/Client) under "Events" and the corresponding event name.

### Examples
A simple ready listener (this also uses the `container` object, see [[here|5) Miscellaneous Information#Iubus-Dependency-Injection---Container]] for more info):
```ts
// In a file like `src/events/ready.ts`
import { container, Event } from "iubus";

export default new Event({
	name: "ready",
	once: true,
	async run() {
		console.log(`Logged in as ${container.client.user?.tag}. Loaded ${container.client.commands.size} commands.`);
	},
});
```

A `guildMemberAdd` listener that greets new members:
```ts
import { Event } from "iubus";

export default new Event({
	name: "guildMemberAdd",
	run(member) {
		const { guild } = member;
		const channel = guild.systemChannel;
		if (channel) channel.send(`Welcome to ${guild.name}, ${member.user.tag}!`);
	},
});
```

## Iubus Events
Iubus also provides so called `Iubus Events` that get emitted whenever something related to iubus happens inside the framework, e.g. commands being auto-deployed or an inhibitor being run. Listeners to these events are created in the exact same way as regular `Event`s, except the constructor is called `IubusEvent` and doesn't have a `once` option. The corresponding directory client option is `dirs.iubusEvents`. 

### List of IubusEvents 
Here's a list of available iubus events, displayed in the following syntax: 

- `eventKey`: description (minus a "emitted when")
  - `type of param1`: description of first payload parameter
  - ... further parameters that are passed
---
- `commandRun`: a command run methods gets executed
  - `BaseCommand`: the command object which was executed
  - `CommandInteraction`: the interaction that was received for this command to fire
- `autocompleteRun`: an autocomplete method gets exectued
  - `ChatInputCommand`: the command object whose autocomplete method was triggered
  - `AutocompleteInteraction`: the autocomplete interaction that triggered the method
- `inhibitorRun`:  an Inhibitor was ran
  - `boolean`: the result of the Inhibitor (i.e. the return value of the inhibitors run method)
  - `Inhibitor`: the inhibitor that was ran
  - `CommandInteration`: the interaction that was received for the command and inhibitor to trigger
  - `BaseCommand`: the command the interaction was received on and the inhibitor is attached to

- `commandRegister`: a command is registered and attached to the `IubusClient`
  - `BaseCommand`: the command that was attached to the client
- `eventRegister`: an `Event` is registered and a listener is attached to the client
  - `Event`: the event that was registered
- `inhibitorRegister`: `Inhibitor` is registered and attached to the client
  - `Inhibitor`: the inhibitor that was registered

- `commandsDeploy`: emitted when iubus deploys commands to the Discord API. This only gets emitted for auto-redeploys, as Iubus needs access to your `IubusClient` to emit iubus events.
  - `ApplicationCommandData[]`: the commands that were sent to the Discord API
  - `DeployOptions`: the options that configured the command deployment. These were defined by you in the `deploy` option when instantiating a `IubusClient`.

## Example
A simple listener that logs when Iubus re-deploys commands to the Discord API automatically
```ts
// inside a file like ./src/events/iubus/commandsDeploy.ts
import { IubusEvent } from "iubus";

export default new IubusEvent({
	name: "commandsDeploy",
	run(cmds, opts) {
		console.log(`Deployed ${cmds.length} ${opts.deployGlobally ? "globally" : `to ${opts.guildId}`}!`);
	},
});
```