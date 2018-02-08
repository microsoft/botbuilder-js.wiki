While the v4 SDK no longer includes a built-in prompt system, a couple of helper packages are provided that make it pretty easy to ask the user questions. 

- [Installing Packages](#installing-packages)
- [Asking Questions](#asking-questions)
- [Recognizing Numbers](#recognizing-numbers)

### Installing Packages
Use npm to add these libraries to your bots package.json file:

```bash
npm install --save @microsoft/recognizers-text-suite@preview
npm install --save botbuilder-choices@preview
```

### Asking Questions
Asking the user a question is pretty simple. You'll need to add the [BotStateManager](/Microsoft/botbuilder-js/tree/master/doc/botbuilder/classes/botbuilder.botstatemanager.md) and a [Storage](/Microsoft/botbuilder-js/tree/master/doc/botbuilder/interfaces/botbuilder.storage.md) provider to your bots middleware stack. This will give your the ability for your bot to remember that it just asked the user a question when the user replies with their answer:

```JavaScript
const { BotStateManager, MemoryStorage } = require('botbuilder');

const bot = new Bot(adapter)
    .use(new MemoryStorage())
    .use(new BotStateManager())
    .onReceive((context) => {
        if (context.request.type === 'message') {
            if (context.state.conversation.prompt === undefined) {
                // Prompt user for their name
                context.state.conversation.prompt = 'name';
                context.reply(`Hi. What's your name?`);
            } else {
                // Save their answer
                const name = context.request.text;
                context.state.user.name = name;
                context.state.conversation.prompt = undefined;
                context.reply(`Nice to meet you ${name}`);
            }
        }
    });
``` 

On the first turn with the user the `prompt` field will be `undefined` so we simply set it and ask the user for their name. When the user replies, the `prompt` field will be set so we'll fall through to the else block where we save their response. 

This pattern can easily be extended to ask the user a sequence of questions:

```JavaScript
const { BotStateManager, MemoryStorage } = require('botbuilder');

const bot = new Bot(adapter)
    .use(new MemoryStorage())
    .use(new BotStateManager())
    .onReceive((context) => {
        if (context.request.type === 'message') {
            if (context.state.conversation.prompt === undefined) {
                // Prompt user for their name
                context.state.conversation.prompt = 'name';
                context.reply(`Hi. What's your name?`);
            } else if (context.state.conversation.prompt === 'name') {
                // Save their answer
                const name = context.request.text;
                context.state.user.name = name;

                // Prompt for their location
                context.state.conversation.prompt = 'location';
                context.reply(`Nice to meet you ${name}. Where do you live?`);
            } else {
                // Save their answer
                const location = context.request.text;
                context.state.user.location = location;
                context.state.conversation.prompt = undefined;
                context.reply(`Oh... I've heard of ${location}. It sounds like a lovely place.`);
            }
        }
    });
``` 

There are any number of other approaches you could take to tracking where this bot is conversationally with the user, but they will all likely build off this simple pattern.

### Recognizing Numbers
The [Microsoft/Recognizers-Text](https://github.com/Microsoft/Recognizers-Text) project on GitHub, makes the built-in entity recognizers that [LUIS](https://www.luis.ai/home) uses available for use in your own bot. For JavaScript these are available for install via npm as part of the `@microsoft/recognizers-text-suite` package. Detailed samples are available on the projects GitHub repo but I'll show a few code snippets for some of the more common usage patterns.

Recognizing numbers in both numerical ("100") and word ("one hundred") is easily accomplished using the NumberModel:

```JavaScript
const Recognizers = require('@microsoft/recognizers-text-number');

const numberModel = Recognizers.NumberRecognizer.instance.getNumberModel("en-us");

const bot = new Bot(adapter)
    .use(new MemoryStorage())
    .use(new BotStateManager())
    .onReceive((context) => {
        if (context.request.type === 'message') {
            if (!context.state.conversation.loggedIn) {
                if (context.state.conversation.prompt === undefined) {
                    // Prompt user for their pin
                    context.state.conversation.prompt = 'pin';
                    context.reply(`What is your PIN number?`);
                } else {
                    // Recognize pin
                    numberModel.parse(utterance).forEach((entity) => {
                        // Validate pin
                        const pin = parseInt(entity.resolution.value);
                        if (pin === context.state.user.pin) {
                            context.state.conversation.loggedIn = true;
                        }
                    });

                    // Re-prompt if not a valid pin
                    if (context.state.conversation.loggedIn) {
                        context.state.conversation.prompt = undefined;
                        return botLogic(context);
                    } else {
                        context.reply(`I'm sorry. That's not a valid PIN. What is your PIN number?`);
                    }
                }
            } else {
                return botLogic(context);
            }
        }
    });
``` 
