The v4 SDK has an all new multi-phase middleware system that lets you create rich plugins for your bots as well as other people's bots. What can you do in middleware? Just about anything... Every activity coming into or out of your bot flows through middleware. 

- [Overview](#overview)
- [Implementing contextCreated()](#implementing-contextcreated)
- [BotContext Lifetime](#botcontext-lifetime)
- [Implementing receiveActivity()](#implementing-receiveactivity)
- [Implementing postActivity()](#implementing-postactivity)
- [Short Circuiting Routing](#short-circuiting-routing)
- [Fallback Request Processing](#fallback-request-processing)

### Overview
Middleware is just a normal class or JSON object that implements one or more of three optional functions; [Middleware.contextCreated()](/Microsoft/botbuilder-js/tree/master/doc/botbuilder/interfaces/botbuilder.middleware.md#optional-contextcreated), [Middleware.receiveActivity()](/Microsoft/botbuilder-js/tree/master/doc/botbuilder/interfaces/botbuilder.middleware.md#optional-receiveactivity), and/or [Middleware.postActivity()](/Microsoft/botbuilder-js/tree/master/doc/botbuilder/interfaces/botbuilder.middleware.md#optional-postactivity). You add middleware to your bot using [Bot.use()](/Microsoft/botbuilder-js/tree/master/doc/botbuilder/classes/botbuilder.bot.md#use). As activities flow in and out of the bot, the various methods you've implemented will be called to give you an opportunity to inspect/modify the incoming or outgoing activity.

What should you do as middleware versus as part of your bot's logic? That's largely up to you but anything you want to either do "every time" or at "any time" is potentially a good candidate to be done as middleware. 

### Implementing contextCreated()
The [BotContext](/Microsoft/botbuilder-js/tree/master/doc/botbuilder/interfaces/botbuilder.__global.botcontext.md) object is a key component that your bot uses to persist conversation state and to communicate with the user. Anytime the bot creates a new instance of the context object it calls every middlewares `contextCreated()` method giving registered plugins an opportunity to either extend the context object with new properties & methods or perform some task like logging the begining of a turn with the user. For a simple example lets create a piece of middleware that logs every time contextCreated() is called:

```JavaScript
bot.use({
    contextCreated: (context, next) => {
        const conversationId = context.conversationReference.conversation.id 
        console.log(`contextCreated: called for '${conversationId}'`);
        return next();
    }
});
```

Calling `next()` causes execution to continue to the next piece of middleware. All middleware methods are required to return a [promise](https://www.promisejs.org/) and since the `next()` function returns the promise from the next piece of middleware it's often simple enough to just `return next()`. The fact `next()` returns a promise is powerful though because it lets you write code that runs **after** the rest of the middleware stack has run. We can extnd our logger to log the trailing edge of the call as well:

```JavaScript
bot.use({
    contextCreated: (context, next) => {
        const conversationId = context.conversationReference.conversation.id 
        console.log(`contextCreated: called for '${conversationId}'`);
        return next().then(() => {
                console.log(`contextCreated: completed for '${conversationId}'`);
            });
    }
});
```

### BotContext Lifetime 
Middleware is executed in the order its added and the flow varies slightly for **reactive messaging** versus **proactive messaging**.  In the reactive case where the bot is responding to a activity received from the user, the activity flows from `adapter.onReceive() ==> each contextCreated() ==> each receiveActivity() ==> onReceive()`. Once the bots logic in the `onReceive()` handler completes, the promise chain built up by all of these calls will be `resolved()` giving every piece of middleware an opportunity to execute code of the trailing edge of the stack. 

Once the execution of the promise chain returned by `contextCreated()` fully resolves things aren't quite finished yet. At that point the bot will flush any queued up responses for the user. This results in a new series of calls through the middleware set that look like `each postActivity() ==> adapter.post()`. Again, each piece of middleware is executed in the order they're added and they have an opportunity to execute logic on both the leading and trailing edges of the call. 

Upon completion of the flush the context object is disposed of and calls to any of its methods will result in an exception being raised.

The proactive flow is very similar and looks like `bot.createContext() ==> each contextCreated() ==> onReady()`. Your call to [bot.createContext()](/Microsoft/botbuilder-js/tree/master/doc/botbuilder/classes/botbuilder.bot.md#createcontext) triggers the calling of every middlewares `contextCreated()` method before calling the `onReady()` handler you passed in. Once your logic finishes executing the promise chain will be resolved and then any queued up responses will be flushed and the context destroyed.

Because of the multi-phase nature of the bots middleware stack the complete lifetime of the `BotContext` is from the leading edge of the call to `contextCreated()` to the trailing edge of the last call to `postActivity()`. I say last call because the bot can manually flush queued up responses which will results in an additional call to `postActivity()`.

### Implementing receiveActivity()
As outlined in the flow described [above](#botcontext-lifetime) a middlewares `receiveActivity()` method is called anytime the bot receives an activity from the user. This is a great place to perform things like machine translation or sentiment analysis on a users message or handle a common user request like asking to start over. Lets expand on the implementation of our logger middleware:

```JavaScript
bot.use({
    contextCreated: (context, next) => {
        const conversationId = context.conversationReference.conversation.id 
        console.log(`contextCreated: called for '${conversationId}'`);
        return next().then(() => {
                console.log(`contextCreated: completed for '${conversationId}'`);
            });
    },
    receiveActivity: (context, next) => {
        const conversationId = context.conversationReference.conversation.id 
        console.log(`receiveActivity: called for '${conversationId}'`);
        return next().then(() => {
                console.log(`receiveActivity: completed for '${conversationId}'`);
            });
    }
});
```

As you can see the logic for implementing `receiveActivity()` is basically identical to the logic for `contextCreated()`. The difference is really just when the two methods are called. The `receieveActivity()` method is called after **all** of the `contextCreated()` have been called so it's possible (and likely) that the context object has been extended to include a bunch of additional members and state. 

### Implementing postActivity()
Your middlewares `postActivity()` method is called anytime the context response queue is flushed. This will happen at least once just before the context object is disposed of but can also happen anytime the bot manually flushes the response queue. Lets update our logger to log out the number of activities the bot sends:

```JavaScript
bot.use({
    contextCreated: (context, next) => {
        const conversationId = context.conversationReference.conversation.id 
        console.log(`contextCreated: called for '${conversationId}'`);
        return next().then(() => {
                console.log(`contextCreated: completed for '${conversationId}'`);
            });
    },
    receiveActivity: (context, next) => {
        const conversationId = context.conversationReference.conversation.id 
        console.log(`receiveActivity: called for '${conversationId}'`);
        return next().then(() => {
                console.log(`receiveActivity: completed for '${conversationId}'`);
            });
    },
    postActivity: (context, activities, next) => {
        const conversationId = context.conversationReference.conversation.id 
        console.log(`postActivity: called for '${conversationId} with ${activities.length} activities`);
        return next().then(() => {
                console.log(`postActivity: ${activities.length} activities sent for '${conversationId}'`);
            }, (err) => {
                console.error(`postActivity: error sending activities for '${conversationId}': ${err.toString()}`);
                return err;
            });
    }
});
```

The signature for `postActivity()` is a little different in that it gets passed an array of the activities being sent. Your middleware is free to inspect, modify, and even add/remove activites to & from the array.  The sample shows how to log errors that occur during the actual delivery of the activities to the user and while you could `catch()` the error and prevent it from propogating, as a best practice you should return the error down the chain so that other middleware can perform their own error handling logic. 

### Short Circuiting Routing
One thing you might want to do in middleware is to short circuit any further routing of a received activity. You can do that by simply not calling `next()` and instead return a resolved promise. Let's create a piece of middleware that will send a reply and prevent any further routing of the request anytime the user says "ping":

```JavaScript
bot.use({
    receiveActivity: (context, next) => {
        const utterance = (context.request.text || '').trim().toLowerCase();
        if (utterance === 'ping') {
            context.reply(`pong`);
            return Promise.resolve();
        } else {
            return next();
        }
    }
});
```

### Fallback Request Processing
Another thing thing you might need to do is conditionally process a request should nothing else handle it. This is easily accomplished using the trailing edge of the `receiveActivity()` method in combination with the [context.responded](/Microsoft/botbuilder-js/tree/master/doc/botbuilder/interfaces/botbuilder.__global.botcontext.md#responded) property. Let's create a simple piece of middleware that automatically says "I didn't understand" should the bot fail to handle the request:

```JavaScript
bot.use({
    receiveActivity: (context, next) => {
        return next().then(() => {
                if (!context.responded) {
                    context.reply(`I didn't understand`);
                }
            });
    }
});
```
