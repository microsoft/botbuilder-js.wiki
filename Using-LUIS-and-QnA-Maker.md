- [Using LUIS](#using-luis)
- [Using QnA Maker](#using-qna-maker)

## Using LUIS
You can easily add rich Language Understanding to your bot using the [LUIS](https://www.luis.ai/home) service and the new [botbuilder-ai](/Microsoft/botbuilder-js/tree/master/doc/botbuilder-aiai/README.md) package. First add the package to your bots package.json file using:

```bash
npm install --save botbuilder-ai@preview
```

Next require/import in the [LuisRecognizer](/Microsoft/botbuilder-js/tree/master/doc/botbuilder-aiai/classes/botbuilder_ai.luisrecognizer.md) class and create an instance bound to your model:

```JavaScript
const { LuisRecognizer } = require('botbuilder-ai');

const appId = '<models id>';
const subscriptionKey = '<your subscription>';
const model = new LuisRecognizer(appId, subscriptionKey);
```

You can configure your bot to call your model for every message received from a user, by simply adding it to your bots middleware stack.  The top scoring intent will be available via the [context.topIntent](./botbuilder/interfaces/botbuilder.__global.botcontext.md#optional-topintent) property:

```JavaScript
const bot = new Bot(adapter)
    .use(model)
    .onReceive((context) => {
        const intentName = context.topIntent ? context.topIntent.name : 'None';
        switch (intentName) {
            case 'Weather':
                return replyWithWeather(context);
            default:
                return replyWithHelp(context);
        }
    });
```

You can also call the models [recognize()](/Microsoft/botbuilder-js/tree/master/doc/botbuilder-aiai/classes/botbuilder_ai.luisrecognizer.md#recognize) method directly from within your bots `onReceive()` to work with the full set of returned intents:

```JavaScript
const bot = new Bot(adapter)
    .onReceive((context) => {
        return model.recognize(context)
            .then((intents) => LuisRecognizer.findTopIntent(intents))
            .then((intent) => {
                switch (intent ? intent.name : 'None') {
                    case 'Weather':
                        return replyWithWeather(context);
                    default:
                        return replyWithHelp(context);
                }
            });
    });
```

## Using QnA Maker
Add simple question and answer support to your bot using the [QnA Maker](https://qnamaker.ai/) service and the new [botbuilder-ai](/Microsoft/botbuilder-js/tree/master/doc/botbuilder-aiai/README.md) package. First add the package to your bots package.json file using:

```bash
npm install --save botbuilder-ai@preview
```

Next require/import in the [QnAMaker](/Microsoft/botbuilder-js/tree/master/doc/botbuilder-aiai/classes/botbuilder_ai.qnamaker.md) class and create an instance bound to your knowledge base:

```JavaScript
const { QnAMaker } = require('botbuilder-ai');

const qna = new QnAMaker({
    knowlegeBaseId: '<knowledge bases id>',
    subscriptionKey: '<your subscription>',
    top: 1
});
```

From within your bots logic call [getAnswers()](/botbuilder-ai/classes/botbuilder_ai.qnamaker.md#getanswers) to query your knowledge base:

```JavaScript
const bot = new Bot(adapter)
    .onReceive((context) => {
        const utterance = context.request.text || '';
        return qna.getAnswers(utterance)
            .then((results) => {
                if (results && results.length > 0) {
                    context.reply(results[0].answer);
                } else {
                    context.reply(`I don't know.`);
                }
            });
    });
```
