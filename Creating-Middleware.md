The v4 SDK has an all new multi-phase middleware system that lets you create rich plugins for your bots as well as other people's bots. What can you do in middleware? Just about anything... Every activity coming into or out of your bot flows through middleware. 

- [Overview](#overview)
- [Adding Middleware](#adding-middleware)
- [Implementing your own Middleware](#implementing-your-own-middleware)
- [BotContext Lifetime ](#botcontext-lifetime )
- [Short Circuiting Routing](#short-circuiting-routing)
- [Fallback Request Processing](#fallback-request-processing)
- [Adding activity handlers](#adding-activity-handlers)

### Overview
Middleware is simply a class that sits between the adapter, which processes and directs incoming messages, and your bot logic, which defines how your bot will interact with the user. As activities flow in and out of the bot, each piece of middleware can inspect or act upon the activity, both before and after the bot logic runs.

What should go in middleware versus your bot logic? Ultimately that is up to you, but good candidates for middleware include:
* storage or persistence
* logging
* translation
* anything that you want to do "every time" or "any time"

### Adding Middleware
Middlewares can be added to your bot by declaring them in the `adapter.use` method. In the sample below, two middlewares are added, the first one is declared externally and the second one is declared inline.

```JavaScript
const adapter = new botbuilder.BotFrameworkAdapter({ 
    appId: process.env.MICROSOFT_APP_ID, 
    appPassword: process.env.MICROSOFT_APP_PASSWORD 
});
const conversationState = new botbuilder.ConversationState(new botbuilder.MemoryStorage());
adapter.use(conversationState);
adapter.use({
     async onProcessRequest (context, next) {
         await context.sendActivity("Preprocessing middleware 1.");
         await next();
         await context.sendActivity("Post processing middleware 1.");
     }
})
```

### Implementing your own Middleware

Each piece of middleware inherits from `Middleware` and always implements `onProcessRequest()`, which is run on every activity that gets sent to your bot. For each piece of middleware added, `onProcessRequest()` gets a chance to modify the context object or perform a task, such as logging, before allowing other middleware or bot logic to interact with the context object as it continues down the pipeline.

To implement your own middle, first define your middleware logic:

**mymiddleware.js**

```javascript
class myMiddleware {
    async onProcessRequest (context, next) {
        await context.sendActivity("Preprocessing middleware 1.");
        await next();
        await context.sendActivity("Post processing middleware 1.");
    }
}

exports.myMiddleware = myMiddleware;
```

Then, include it into your **app.js** bot code and attached it to the `adapter.use()`.

```javascript
const MyMiddleware = require('./mymiddleware');
const myMiddleware = new MyMiddleware.myMiddleware();

const adapter = new botbuilder.BotFrameworkAdapter({ 
    appId: process.env.MICROSOFT_APP_ID, 
    appPassword: process.env.MICROSOFT_APP_PASSWORD 
});
const conversationState = new botbuilder.ConversationState(new botbuilder.MemoryStorage());
adapter.use(myMiddleware);
```

### BotContext Lifetime 
The [BotContext](https://github.com/Microsoft/botbuilder-js/tree/master/doc/botbuilder/interfaces/botbuilder.__global.botcontext.md) object is a key component that your bot uses to persist conversation state and to communicate with the user. Every time a new activity comes in, a new context object is created and is sent through the middleware pipeline.

For each activity, the middleware is executed in the order in which it was added to your bot application. The middleware class implements `onProcessRequest` method of the `Middleware` interface. The code enters the `onProcessRequest()` of the first middleware until it encounters `await next()`, at which point it passes execution to the `onProcessRequest()` method of the second middleware. When that second layer encounters `await next()` it passes it onto the third layer, and so on.

After the last layer executes `await next()`, the bot specific logic runs, and then execution continues after that `await next()` command and continues until `onProcessRequest()` completes, at which point execution is passed back up the stack to the previous layer just after it's `await next()` command.

```
1st middleware layer's `OnProcessRequest()` before `await next()`
    2nd middleware layer's `OnProcessRequest()` before `await next()`
        Bot logic completes
    2nd middleware layer's `OnProcessRequest()` after `await next()`
1st middleware layer's `OnProcessRequest()` after `await next()`
```

Once all `onProcessRequest()` methods are complete, things aren't quite finished. Each `sendActivity()`, `updateActivity()`, and `deleteActivity()` called through this lifetime generates a new thread to manipulate the activity or respond to the user, so each of these activities is executing independently. Each activity being on it's own thread means the order of our responses is not guaranteed, particularly when one task may be more complex than another. It's important to note that normal concurrency and shared resource issues can arise.

### Short Circuiting Routing
In some cases, you may want to stop any further processing of the received activity, which we call short-circuiting. This is useful for cases where the middleware completely takes care of a request, provides an easy response for specific commands, or otherwise can handle an incoming request without the bot logic needing to see it.

Let's create a piece of middleware that will send a reply and prevent any further routing of the request anytime the user says "ping":

```JavaScript
adapter.use(myMiddleware);
adapter.use(async onProcessRequest (context, next) {
    if(context.request.text === "ping"){
        context.sendActivity("pong");
        return;
    }
    else{
        await next();
    }
}});
adapter.use(myOtherMiddleware);
```

In the sample above, when the user sends the message `ping`, the middleware will respond with `pong` and `return` instead of calling `next()`. In this case, all middlewares after this middleware will be skipped.

### Fallback Request Processing
Another thing you might need to do is conditionally process a request should nothing else handle it. This is easily accomplished using the trailing edge of the `onProcessActivity()` method in combination with the [context.responded](/Microsoft/botbuilder-js/tree/master/doc/botbuilder/interfaces/botbuilder.__global.botcontext.md#responded) property. Let's create a simple piece of middleware that automatically says "I didn't understand" should the bot fail to handle the request:

```JavaScript
adapter.use({async onProcessRequest (context, next) {
    await next(); 
    if(!context.responded){
        context.sendActivity("I don't understand.");
    }
}});
```

Note that this might not work in all cases, such as when other middleware might be able to respond to the user or when the bot receives a message correctly but does not reply. In that case, responding with an "I don't understand." would be misleading to users.

### Adding activity handlers
Handlers are useful when you need to do something every time that activity happens for the current context object. Handlers are often added as lambda expressions, which you'll see in this example. Here, we're adding an `onSendActivity()` handler within our middleware code, however handlers can be added in bot code as well.

```javascript
var messageSent = 0; //Count the number of messages the bot has sent so far.
adapter.use({async onProcessRequest (context, next) {
        await context.sendActivity("Preprocessing middleware. Messages sent: " + messageSent);
        
        // add a handler to the sendActivity pipeline
        await context.onSendActivity(async (context, activity, next) => {
            messageSent++;
            await next();
        })
        await next();
        await context.sendActivity("Post processing middleware. Total messages sent: " + messageSent);
    }
})
```

In this case, the `onSendActivity` handler simply increments the `messageSent` counter that tracks how many messages have been sent to the user.

Unless otherwise intended, it is important to call `next()` within your handler, otherwise you will short-circuit the activity.

Also, if you are defining the `onSendActivity` handler, do not call `context.sendActivity` from within that handler or an infinite loop will occur. 