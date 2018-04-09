Microsoft provides a couple of rich services which you can use to make your bot richer. You can easily add rich Language Understanding to your bot using the [LUIS](https://www.luis.ai/home) service or add simple question and answer support to your bot using the [QnA Maker](https://qnamaker.ai/) service.

- [Installing Packages](#installing-packages)
- [Using LUIS](#using-luis)
- [Using QnA Maker](#using-qna-maker)

### Installing Packages
Either of these services can be added to your bot using the [botbuilder-ai](/Microsoft/botbuilder-js/tree/master/doc/botbuilder-ai/README.md) package. You can add this package to your project via npm:

```bash
npm install --save botbuilder@preview
npm install --save botbuilder-ai@preview
```

## Using LUIS
First require/import in the [LuisRecognizer](/Microsoft/botbuilder-js/tree/master/doc/botbuilder-ai/classes/botbuilder_ai.luisrecognizer.md) class and create an instance for your LUIS model:

```JavaScript
const { LuisRecognizer } = require('botbuilder-ai');

const model = new LuisRecognizer({
     appId: '<models app id'>,
     subscriptionKey: '<your subscription>',
     serviceEndpoint: 'https://westus.api.cognitive.microsoft.com'
});
```

You can configure your bot to call your model for every message received from a user, by simply adding it to your bots middleware stack:

```JavaScript
adapter.use(model);
```

You can then access the results of the LUIS call from within your bots logic:

```JavaScript
// Listen for incoming requests 
server.post('/api/messages', (req, res) => {
    // Route received request to adapter for processing
    adapter.processActivity(req, res, async (context) => {
        if (context.activity.type === 'message') {
            const results = model.get(context);
            switch (LuisRecognizer.topIntent(results)) {
                case 'Weather':
                    const city = results.entities.city;
                    await replyWithWeather(context, city);
                default:
                    await replyWithHelp(context);
            }
        }
    });
});
```

Any intents recognized in the utterance will be returned as a map of intent names to scores and can be accessed from `results.intents`. A static `LuisRecognizer.topIntent()` method is provided to help simplify finding the top scoring intent for a result set.  

Any entities recognized will be returned as a map of entity names to values and accessed via `results.entities`. Additional entity metadata can be returned by passing a `verbose=true` setting when creating the LuisReocgnizer. The added metadata can then be accessed via `results.entities.$instance`.

## Using QnA Maker
First require/import in the [QnAMaker](/Microsoft/botbuilder-js/tree/master/doc/botbuilder-ai/classes/botbuilder_ai.qnamaker.md) class and create an instance bound to your knowledge base:

```JavaScript
const { QnAMaker } = require('botbuilder-ai');

const qna = new QnAMaker({
    knowledgeBaseId: '<knowledge bases id>',
    subscriptionKey: '<your subscription>',
    top: 1
});
```

You can configure your bot to automatically call QNA maker as your bots fallback request processing logic by simply adding it to your bots middleware stack:

```JavaScript
adapter.use(qna);
```

This will only call QnA Maker after all of your bots main logic runs and only if nothing else in your bot has replied to the user.  For even more control over how and when QnA Maker is called, you can call `qna.answer()` directly from within your bots logic instead of installing it as a piece of middleware:

```JavaScript
// Listen for incoming requests 
server.post('/api/messages', (req, res) => {
    // Route received request to adapter for processing
    adapter.processActivity(req, res, async (context) => {
        if (context.activity.type === 'message') {
            await qna.answer(context).then((handled) => {
                if (!handled) {
                    await context.sendActivity(`I'm sorry. I didn't understand.`);
                }
            });
    
        }
    });
});
```

Another way to customize the QnA Maker is with`qna.generateAnswer()` . This method allows you to choose how to respond with an answer as well as what to do when there is no suitable answer to the question.  

```JavaScript
// Listen for incoming requests 
server.post('/api/messages', (req, res) => {
    // Route received request to adapter for processing
    adapter.processActivity(req, res, async (context) => {
        if (context.activity.type === 'message') {
            // FOR MORE CUSTOMIZATION
            var results = await qna.generateAnswer(context.activity.text);
                if (results && results.length > 0) {
                    await context.sendActivity(results[0].answer);
                } else {
                    await context.sendActivity(`I don't know.`);
                }
    
        }
    });
});
```
