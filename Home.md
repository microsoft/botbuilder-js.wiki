This repository contains code for the JavaScript version of the [Microsoft Bot Builder SDK](https://github.com/Microsoft/BotBuilder). The 4.x version of the SDK is being actively developed and should therefore be used for **EXPERIMENTATION PURPOSES ONLY**. Production bots should continue to be developed using the [v3 SDK](https://github.com/Microsoft/BotBuilder/tree/master/Node). In addition to the JavaScript SDK, Bot Builder supports creating bots in other popular programming languages like [.Net](https://github.com/Microsoft/botbuilder-dotnet), [Python](https://github.com/Microsoft/botbuilder-python), and Java (coming soon).

## Getting Started

The v4 SDK consists of a series of [packages](https://github.com/Microsoft/botbuilder-js/tree/master/libraries) which can be installed from NPM using a special `@preview` tag. To get started first initialize the package for your v4 bot:

```bash
md myBot
cd myBot
npm init
```

Next install the preview bits of the SDK and restify from npm:

```bash
npm install --save botbuilder@preview
npm install --save restify
```

(Note: for some installations the install step for restify is giving an error related to gyp. If this is the case try running this: npm install -g windows-build-tools.)

Paste the code below into a file called `app.js`:

```JavaScript
const botbuilder = require('botbuilder');
const restify = require('restify');

// Create server
let server = restify.createServer();
server.listen(process.env.port || process.env.PORT || 3978, function () {
    console.log(`${server.name} listening to ${server.url}`);
});

// Create adapter (it's ok for MICROSOFT_APP_ID and MICROSOFT_APP_PASSWORD to be blank for now)  
const adapter = new botbuilder.BotFrameworkAdapter({ 
    appId: process.env.MICROSOFT_APP_ID, 
    appPassword: process.env.MICROSOFT_APP_PASSWORD 
});

adapter.use({
    async onTurn (context, next) {
        await context.sendActivity("Preprocessing middleware 1.");
        await next();
        await context.sendActivity("Post processing middleware 1.");
    }
})

// Listen for incoming requests 
server.post('/api/messages', (req, res) => {
    // Route received request to adapter for processing
    adapter.processActivity(req, res, (context) => {
        if (context.activity.type === 'message') {
            return context.sendActivity(`Hello World!`);
        }
    });
});
```

Now start your bot:

```bash
node app.js
```

To interact with your bot, download the [Bot Framework Emulator](https://emulator.botframework.com/), start it up, connect to your bot, and say "hello".
