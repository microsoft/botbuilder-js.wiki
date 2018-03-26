While the v4 SDK no longer includes a built-in prompt system, a couple of helper packages are provided that make it pretty easy to ask the user questions. 

- [Installing Packages](#installing-packages)
- [Asking Questions](#asking-questions)
- [Recognizing Numbers](#recognizing-numbers)
- [Recognizing Booleans](#recognizing-booleans)
- [Recognizing Datetime](#recognizing-datetime)
- [Recognizing Attachments](#recognizing-attachments)
- [Prompting for Choices](#prompting-for-choices)

### Installing Packages
Use npm to add these libraries to your bots package.json file:

```bash
npm install --save @microsoft/recognizers-text-suite@preview
npm install --save botbuilder-choices@preview
```

### Asking Questions
Asking the user a question is pretty simple. You'll need to add the [BotStateManager](/Microsoft/botbuilder-js/tree/master/doc/botbuilder/classes/botbuilder.botstatemanager.md) and a [Storage](/Microsoft/botbuilder-js/tree/master/doc/botbuilder/interfaces/botbuilder.storage.md) provider to your bots middleware stack. This will give your the ability for your bot to remember that it just asked the user a question when the user replies with their answer:

```JavaScript
const { BotFrameworkAdapter, ConversationState, MemoryStorage } = require('botbuilder');
const restify = require('restify');

// Create adapter (it's ok for MICROSOFT_APP_ID and MICROSOFT_APP_PASSWORD to be blank for now)  
const adapter = new botbuilder.BotFrameworkAdapter({ 
    appId: process.env.MICROSOFT_APP_ID, 
    appPassword: process.env.MICROSOFT_APP_PASSWORD 
});

// Add conversation state middleware
const conversationState = new ConversationState(new MemoryStorage()); 
adapter.use(conversationState);

// Listen for incoming requests 
server.post('/api/messages', (req, res) => {
    // Route received request to adapter for processing
    adapter.processRequest(req, res, (context) => {
        if (context.request.type === 'message') {
            const state = conversationState.get(context);
            if (state.prompt === undefined) {
                // Prompt user for their name
                state.prompt = 'name';
                return context.sendActivity(`Hi. What's your name?`);
            } else {
                // Save their answer
                const name = context.request.text;
                state.name = name;
                state.prompt = undefined;
                return context.sendActivity(`Nice to meet you ${name}`);
            }
        }
    });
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
            if (context.state.conversation.prompt === undefined) {
                // Prompt user for a number
                context.state.conversation.prompt = 'number';
                context.reply(`Enter a number.`);
            } else if (context.state.conversation.prompt === 'number') {
                // Recognize number
                const results = numberModel.parse(context.request.text);
                if (results.length > 0 && results[0].resolution) {
                    const value = parseInt(results[0].resolution.value);
                    context.reply(`You entered: ${value}`);
                    delete context.state.conversation.prompt;
                } else {
                    context.reply(`Invalid number. Enter a number.`);
                }
            }
        }
    });
``` 

### Recognizing Booleans
You can use the BooleanModel to recognize yes/no responses as boolean true/false:

```JavaScript
const Recognizers = require('@microsoft/recognizers-text-options');

const booleanModel = Recognizers.OptionsRecognizer.instance.getBooleanModel('en-us');

const bot = new Bot(adapter)
    .use(new MemoryStorage())
    .use(new BotStateManager())
    .onReceive((context) => {
        if (context.request.type === 'message') {
            if (context.state.conversation.prompt === undefined) {
                // Prompt user for a boolean
                context.state.conversation.prompt = 'boolean';
                context.reply(`Say "yes" or "no".`);
            } else if (context.state.conversation.prompt === 'boolean') {
                // Recognize boolean
                const results = booleanModel.parse(context.request.text);
                if (results.length > 0 && results[0].resolution) {
                    const value = results[0].resolution.value;
                    context.reply(`You entered: ${value}`);
                    delete context.state.conversation.prompt;
                } else {
                    context.reply(`Not recognized. Say "yes" or "no".`);
                }
            }
        }
    });
```

### Recognizing Datetime
The DateTimeModel recognizes a wide range of date and time expressions and is compatible with LUIS's [datetimev2 entities](https://docs.microsoft.com/en-us/azure/cognitive-services/luis/pre-builtentities#use-a-prebuilt-datetimev2-entity):

```JavaScript
const Recognizers = require('@microsoft/recognizers-text-date-time');

const dateTimeModel = Recognizers.DateTimeRecognizer.instance.getDateTimeModel('en-us');

const bot = new Bot(adapter)
    .use(new MemoryStorage())
    .use(new BotStateManager())
    .onReceive((context) => {
        if (context.request.type === 'message') {
            if (context.state.conversation.prompt === undefined) {
                // Prompt user for a datetime
                context.state.conversation.prompt = 'datetime';
                context.reply(`Enter a date or time.`);
            } else if (context.state.conversation.prompt === 'datetime') {
                // Recognize datetime
                const results = dateTimeModel.parse(context.request.text);
                if (results.length > 0 && results[0].resolution) {
                    const values = results[0].resolution.values;
                    context.reply(`Date recognized: ${JSON.stringify(values)}`);
                    delete context.state.conversation.prompt;
                } else {
                    context.reply(`Invalid date. Enter a date or time.`);
                }
            }
        }
    });
```

### Recognizing Attachments
Prompting the user to upload an image and then recognizing the uploaded attachment is simply a matter of looking at the `context.request.attachments` field instead of `context.request.text`:

```JavaScript
const bot = new Bot(adapter)
    .use(new MemoryStorage())
    .use(new BotStateManager())
    .onReceive((context) => {
        if (context.request.type === 'message') {
            if (context.state.conversation.prompt === undefined) {
                // Prompt user for an image
                context.state.conversation.prompt = 'image';
                context.reply(`Send me an image.`);
            } else if (context.state.conversation.prompt === 'image') {
                // Recognize uploaded attachment
                const attachments = context.request.attachments || [];
                if (attachments.length > 0) {
                    context.reply(`You uploaded ${attachments.length} image(s)`);
                    delete context.state.conversation.prompt;
                } else {
                    context.reply(`I didn't get anything. Please upload an image.`);
                }
            }
        }
    });
```

### Prompting for Choices
With the [botbuilder-choices](https://github.com/Microsoft/botbuilder-js/blob/master/doc/botbuilder-choices/README.md) package you can use the [ChoiceStyler](https://github.com/Microsoft/botbuilder-js/tree/master/doc/botbuilder-choices/classes/botbuilder_choices.choicestyler.md) to generate a rich prompt with a dynamically formatted list of choices and the [recognizeChoices()](https://github.com/Microsoft/botbuilder-js/blob/master/doc/botbuilder-choices/README.md#recognizechoices) function to then identify the users selection:

```JavaScript
const { ChoiceStyler, recognizeChoices } = require('botbuilder-choices');

const choices = ['red', 'green', 'blue'];

const bot = new Bot(adapter)
    .use(new MemoryStorage())
    .use(new BotStateManager())
    .onReceive((context) => {
        if (context.request.type === 'message') {
            if (context.state.conversation.prompt === undefined) {
                // Prompt user for a choice
                context.state.conversation.prompt = 'choice';
                const prompt = ChoiceStyler.forChannel(context, choices, `Pick a color`);
                context.reply(prompt);
            } else if (context.state.conversation.prompt === 'choice') {
                // Recognize choice
                const results = recognizeChoices(context.request.text, choices);
                if (results.length > 0) {
                    const choice = results[0].resolution;
                    context.reply(`Choice recognized: ${JSON.stringify(choice)}`);
                    delete context.state.conversation.prompt;
                } else {
                    context.reply(ChoiceStyler.forChannel(context, choices, `I didn't get that. Pick a color`));
                }
            }
        }
    });
``` 
