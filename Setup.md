To get started with Iubus, you will have to tell it some things about how your project is structured (like where your command files live). This is really simple and only consists of constructing a new `IubusClient` object and logging it in with the usual `#login` method. This `IubusClient` acts as your discord.js client and an entry point to Iubus that controls everything needed for the framework to function. You should do this in your entry file: 
```ts
import { IubusClient } from "iubus";

const client = new IubusClient({
    intents: /* ... */,
    commandDir: "./dist/commands/",
    eventDir: "./dist/events/",
});

client.login("YOUR_TOKEN");
```
And that's all that should be necessary for setting up Iubus! Upon calling `#login`, Iubus automatically scans your command directory (if one is provided) and looks for exports that are `Command`s (and the same for events). 
It also automatically attaches an `interactionCreate` listener to your client required for Iubus to function that deals with processing interactions.

Note for the `*Dir` properties: These have to be relative to where you start your node process. So, if you start your process at `/path/to/project/`, then, with the above example, Iubus will scan `/path/to/project/dist/commands/` for command files.
### Iubus Options

| property     | description                                 | required |
| ------------ | ------------------------------------------- | -------- |
| `commandDir` | The directory containing your command files | false    |
| `eventDir`   | The directory containing your event files   | false    |
