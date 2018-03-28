When you think about the exchange of messages between your bot and the user, you're probably thinking about the scenario where the user sends a message to your bot and your bot then replies to the user with a message of its own. We call this **Reactive Messaging** and it's by far the most common flow that you should optimize your bots code for.

It is possible, however, for your bot to initiate a conversation with the user by sending them a message first. We call this **Proactive Messaging** and while the code you'll write to send a proactive message is very similar to what you'd write in the reactive case, there are a few differences that's worth exploring.

The first thing to note is that before you can send a proactive message to a user, the user will have to send at least one reactive style message to your bot. There are two reasons for this. 

The first is you need to get the a reference to the `request` object and save it somewhere for future use. You can think of the `request` object as the users address as it contains information about the channel they came in on, their user ID, the conversation ID, and even the server that should receive any future messages. This object is simple JSON and should be saved whole without tampering. 

The second reason you need to wait for the user to message your bot is that most channels by policy won't let a bot initiate conversations with users they've never spoken too before. Depending on the channel the user might need to explicitly add the bot to a conversation or at a minimum send an initial message to the bot.

Let's start with a short code snippet that shows how to save the conversation reference anytime the user says subscribe:

```JavaScript
const { MemoryStorage } = require('botbuilder');

const storage = new MemoryStorage();

// Listen for incoming requests 
server.post('/api/messages', (req, res) => {
    // Route received request to adapter for processing
    adapter.processRequest(req, res, (context) => {
        if (context.request.type === 'message') {
            const utterances = (context.request.text || '').trim().toLowerCase()
            if (utterances === 'subscribe') {
                const reference = context.request;
                const userId = reference.id;
                const changes = {};
                changes['reference/' + userId] = reference;
                return storage.write(changes)
                    .then(() => subscribeUser(userId))
                    .then(() => {
                        return context.sendActivity(`Thank You! We will message you shortly.`);
                    });
            } else{
                return context.sendActivity("Say 'subscribe'");
            }
    
        }
    });
});
```

The snippet uses a simple [MemoryStorage](/botbuilder/classes/botbuilder.memorystorage.md) provider to store the reference to the user but you can replace this with your actual storage provider. Once the reference is successfully saved then we call `subscribeUser()` and finally notifies the user that they're now subscribed.

The `subscribeUser()` function is what sets up the actual subscription so lets take a look at a very simple implementation that starts a 2 second timer and proactively messages the user once the timer elapses:

```JavaScript
function subscribeUser(userId) {
    setTimeout(() => {
        createContextForUser(userId, (context) => {
            context.sendActivity("You have been notified");
        })
    }, 2000);
}

function createContextForUser(userId, callback) {
    const referenceKey = 'reference/' + userId;
    return storage.read([referenceKey])
        .then((rows) => rows[referenceKey])
        .then((reference) => callback(adapter.createContext(reference)) )
          
}
```

The `subscribeUser()` function sets a timer which then calls a `createContextForUser()` function. That function retrieves the conversation reference for the user from storage and then passes that to the bots [createContext()](/Microsoft/botbuilder-js/tree/master/doc/botbuilder/classes/botbuilder.bot.md#createcontext) method. The created context object will be returned to the `callback` handler and you're then free to do pretty much anything you would normally do in your bots `onProcessRequest()` handler. The caveats being:

- No activity was received so [context.request](/Microsoft/botbuilder-js/tree/master/doc/botbuilder/interfaces/botbuilder.__global.botcontext.md#request) will be `undefined`. 
- Any registered middleware will have had its [contextCreated()](/Microsoft/botbuilder-js/tree/master/doc/botbuilder/interfaces/botbuilder.middleware.md#optional-contextcreated) method called but not its [receiveActivity()](/Microsoft/botbuilder-js/tree/master/doc/botbuilder/interfaces/botbuilder.middleware.md#optional-receiveactivity) method. Again that's because no activity was actually received.

