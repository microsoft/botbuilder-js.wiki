While the v4 SDK no longer includes a built-in prompt system, a couple of helper packages are provided that make it pretty easy to ask the user questions. 

- [Installing Packages](#installing-packages)
- [Asking Questions](#asking-questions)
- [Using Prompts](#using-prompts)
- [Input validation](#input-validation)
- [Prompt types](#prompt-types)

### Installing Packages
Use npm to add these libraries to your bots package.json file:

```bash
npm install --save botbuilder@preview
npm install --save botbuilder-prompts@preview
```

### Asking Questions
Asking the user a question is pretty simple. You'll need to add the [ConversationState](/Microsoft/botbuilder-js/blob/master/doc/botbuilder/classes/botbuilder.conversationstate.md) class to your bots middleware stack. This will give you the ability for your bot to remember that it just asked the user a question when the user replies with their answer:

```JavaScript
const { BotFrameworkAdapter, ConversationState, MemoryStorage } = require('botbuilder');
const restify = require('restify');

// Create server
let server = restify.createServer();
server.listen(process.env.port || process.env.PORT || 3978, function () {
    console.log(`${server.name} listening to ${server.url}`);
});

// Create adapter (it's ok for MICROSOFT_APP_ID and MICROSOFT_APP_PASSWORD to be blank for now)  
const adapter = new BotFrameworkAdapter({ 
    appId: process.env.MICROSOFT_APP_ID, 
    appPassword: process.env.MICROSOFT_APP_PASSWORD 
});

// Add conversation state middleware
const conversationState = new ConversationState(new MemoryStorage()); 
adapter.use(conversationState);

// Listen for incoming requests 
server.post('/api/messages', (req, res) => {
    // Route received request to adapter for processing
    adapter.processActivity(req, res, async (context) => {
        if (context.activity.type === 'message') {
            const state = conversationState.get(context);
            if (!('prompt' in state)) {
                // Prompt user for their name
                state.prompt = 'name';
                await context.sendActivity(`Hi. What's your name?`);
            } else {
                // Save their answer
                const name = context.activity.text;
                state.name = name;
                state.prompt = undefined;
                await context.sendActivity(`Nice to meet you ${name}`);
            }
        }
    });
});
``` 

On the first turn with the user the `prompt` field will be `undefined` so we simply set it and ask the user for their name. When the user replies, the `prompt` field will be set so we'll fall through to the else block where we save their response. 

This pattern can easily be extended to ask the user a sequence of questions:

```JavaScript
// Listen for incoming requests 
server.post('/api/messages', (req, res) => {
    // Route received request to adapter for processing
    adapter.processActivity(req, res, async (context) => {
        if (context.activity.type === 'message') {
            const state = conversationState.get(context);
            if (!('prompt' in state)) {
                // Prompt user for their name
                state.prompt = 'name';
                await context.sendActivity(`Hi. What's your name?`);
            } else if (state.prompt === 'name') {
                // Save their answer
                const name = context.activity.text;
                state.name = name;

                // Prompt for their location
                state.prompt = 'location';
                await context.sendActivity(`Nice to meet you ${name}. Where do you live?`);
            } else {
                // Save their answer
                const location = context.activity.text;
                state.location = location;
                state.prompt = undefined;
                await context.sendActivity(`Oh... I've heard of ${location}. It sounds like a lovely place.`);
            }
        }
    });
});
``` 

There are any number of other approaches you could take to tracking where this bot is conversationally with the user, but they will all likely build off this simple pattern.

### Using Prompts
The `botbuilder-prompts` package provides a number of helper functions to assist with prompting the user for specific types of information.  The [createNumberPrompt()](/Microsoft/botbuilder-js/tree/master/doc/botbuilder-prompts#createnumberprompt) function, for instance, will return a [NumberPrompt](/Microsoft/botbuilder-js/blob/master/doc/botbuilder-prompts/interfaces/botbuilder_prompts.numberprompt.md) that can be used to ask the user to enter a number.  This will recognize numbers in a users reply in both numerical ("100") and word ("one hundred") form:

Add the botbuilder-prompts package:
```JavaScript
npm install --save botbuilder-prompts@preview
```

```JavaScript
const { createNumberPrompt } = require('botbuilder-prompts');

// Create age prompt
const agePrompt = createNumberPrompt();

// Listen for incoming requests 
server.post('/api/messages', (req, res) => {
    // Route received request to adapter for processing
    adapter.processActivity(req, res, async (context) => {
        if (context.activity.type === 'message') {
            const state = conversationState.get(context);
            if (!('prompt' in state)) {
                // Prompt user for their age
                state.prompt = 'age';
                await agePrompt.prompt(context, `Hi. How old are you?`);
            } else {
                // Attempt to recognize the users response
                var age = await agePrompt.recognize(context)
                try{
                    if (age !== undefined) {
                        // Save their answer
                        state.age = age;
                        state.prompt = undefined;
                        await context.sendActivity(`An old soul I see :)`);
                    }else {
                        await agePrompt.prompt(context, `I'm sorry I didn't understand. Please enter an age between 1 and 100.`);
                   }
                } catch(err){
                    console.log('Error', err)
                }
            }
        }
    });
});
```

This sample follows our basic pattern for asking a user questions but adds in the `NumberPrompt` helper to assist with recognizing their response.  While it's advised to send the prompt using `NumberPrompt.prompt()` it's not actually required so you're fine prompting the user using `context.sendActivity()` and then just using `NumberPrompt.recognize()` to parse their response.

### Input validation
One issue with our current age prompt sample is that it will let the user enter any number (negative or positive) for an age.  If we want to restrict their input to be between say 1 and 100 we can add a custom validator callback to our prompt:

```JavaScript
const agePrompt = createNumberPrompt((context, value) => {
     if (value !== undefined && value >= 1 && value <= 100) {
          return Math.floor(value);
     } 
     return undefined;
});
```  

When `recognize()` is called on a prompt with a custom validator, the prompt will recognize the users input as normal but the value recognized will be passed to the validator function before its returned to the caller.  The validator is free to perform any post processing it wants. In our example we're both verifying that the input is between 1 and 100 and then we're rounding off recognized value to an Integer before returning it to the caller.

### Prompt types
The `botbuilder-prompts` package comes with these predefine prompt types:
* [createNumberPrompt()](/Microsoft/botbuilder-js/blob/master/doc/botbuilder-prompts/README.md#createnumberprompt) 
* [createAttachmentPrompt()](/Microsoft/botbuilder-js/blob/master/doc/botbuilder-prompts/README.md#createattachmentprompt)
* [createChoicePrompt()](/Microsoft/botbuilder-js/blob/master/doc/botbuilder-prompts/README.md#createchoiceprompt)
* [createConfirmPrompt()](/Microsoft/botbuilder-js/blob/master/doc/botbuilder-prompts/README.md#createconfirmprompt)
* [createDatetimePrompt()](/Microsoft/botbuilder-js/blob/master/doc/botbuilder-prompts/README.md#createdatetimeprompt) 
* [createTextPrompt()](/Microsoft/botbuilder-js/blob/master/doc/botbuilder-prompts/README.md#createtextprompt) 

All these prompt types follow the same basic usage pattern as the one presented in the samples above.