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