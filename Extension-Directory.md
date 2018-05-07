The Bot Builder SDK takes a layered approach to bot development. A small core provides orchestration logic to manage the flow of activities (messages) into and out of your bot. The components below can be layered on top of this core to help bring your bot to life. If you've created an extension you'd like listed, just file a [new issue](https://github.com/Microsoft/botbuilder-js/issues/new) asking us to add your extension to the directory.

> jump to: [Adapters](#adapters) - [Analytics](#analytics) - [Conversation](#conversation) - [Language Generation](#language-generation) - [Language Translation](#language-translation) - [Language Understanding](#language-understanding) - [Memory](#memory) - [Middleware](#middleware) - [Other](#other)

## Adapters

- [botbuilder-botbldr](https://github.com/billba/botbldr) - Get up and running quickly with BotBuilder v4 with bot classes that add features to context and hide the messy plumbing.

## Analytics

## Conversation

- [botbuilder-ai](https://www.npmjs.com/package/botbuilder-ai) - Contains a class for calling the QnA Maker service.
- [botbuilder-dialogs](https://www.npmjs.com/package/botbuilder-dialogs) - A simple dialog based system for managing a bots conversations.
- [botbuilder-prompts](https://www.npmjs.com/package/botbuilder-prompts) - Lightweight prompt library for asking the user questions.
- [botbuilder-toybox-controls](https://www.npmjs.com/package/botbuilder-toybox-controls) - A collection of controls designed to simplify building bots.
- [promptly-js](https://github.com/cmayomsft/promptly-js) - A conversation modelling library for building bots with Bot Builder SDK V4.
- [Topical](https://github.com/billba/topical) - A framework for modeling conversations using the Topics pattern.

## Language Generation

## Language Translation
- [botbuilder-ai](https://www.npmjs.com/package/botbuilder-ai) - Contains classes for doing machine translation.
- [botbuilder-translate](https://www.npmjs.com/package/botbuilder-translate) - A piece of middleware that will automatically translate incoming and outgoing messages. The developer has the ability to provide their own conversation logic for managing the users switching of language. 

## Language Understanding

- [botbuilder-ai](https://www.npmjs.com/package/botbuilder-ai) - Contains an intent recognizer for calling the LUIS service.
- [@microsoft/recognizers-text-suite](https://github.com/Microsoft/Recognizers-Text) - A suite of entity recognizers which can be used to recognizes things like dates and numbers in a users reply to a prompt.

## Memory 

- [botbuilder-azure](https://www.npmjs.com/package/botbuilder-ai) - Contains classes for persisting a bots state to Azure services like Table Storage, Blob Storage, and CosmosDB.
- [botbuilder-toybox-memories](https://www.npmjs.com/package/botbuilder-toybox-memories) - A forward thinking state management system for bots.

## Middleware

- [botbuilder-filter](https://github.com/ryanvolum/botbuilder-filter) - A BotBuilder v4 extension for filtering middleware using a developer-defined predicate.
- [botbuilder-timeoutwarning-middleware](https://www.npmjs.com/package/botbuilder-timeoutwarning-middleware) - Monitors incoming request to make sure they're not taking longer then 10 seconds and logs a warning if they are.
- [botbuilder-toybox-extensions](https://www.npmjs.com/package/botbuilder-toybox-extensions) - A collection of useful middleware for your bot.

## Other

- [botbuilder-toybox-extensions](https://www.npmjs.com/package/botbuilder-toybox-extensions) - Contains classes for formatting non-message activities like "typing", "event", "delay", "endOfConversatiuon", etc.

