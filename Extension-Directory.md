The Bot Builder SDK takes a layered approach to bot development. A small core provides orchestration logic to manage the flow of activities (messages) into and out of your bot. The components below can be layered on top of this core to help bring your bot to life. If you've created an extension you'd like listed, just file a [new issue](https://github.com/Microsoft/botbuilder-js/issues/new) asking us to add your extension to the directory.

> jump to: [Adapters](#adapters) - [Analytics](#analytics) - [Conversation](#conversation) - [Language Generation](#language-generation) - [Language Translation](#language-translation) - [Language Understanding](#language-understanding) - [Memory](#memory) - [Middleware](#middleware) - [Other](#other)

## Adapters

- [botbuilder-services](https://github.com/Microsoft/botbuilder-js/blob/master/doc/botbuilder-services/README.md) - Contains an adapter for connecting to the Microsoft Bot Framework and the Bot Framework Emulator.
- [botbuilder-node](https://github.com/Microsoft/botbuilder-js/blob/master/doc/botbuilder-node/classes/botbuilder_node.consoleadapter.md) - Contains an adapter for chatting with a user from the command line via a console window.

## Analytics

## Conversation

- [botbuilder-ai](https://github.com/Microsoft/botbuilder-js/blob/master/doc/botbuilder-ai/classes/botbuilder_ai.qnamaker.md) - Contains a class for calling the QnA Maker service.
- [botbuilder-toybox-dialogs](https://github.com/Stevenic/botbuilder-toybox/wiki/Dialogs) - Adds a simple dialog based system for managing a bots conversations.
- [botbuilder-toybox-prompts](https://github.com/Stevenic/botbuilder-toybox/wiki/Prompts) - Lightweight prompt library for asking the user questions.
- [promptly-js](https://github.com/cmayomsft/promptly-js) - A conversation modelling library for building bots with Bot Builder SDK V4.
- [Topical](https://github.com/billba/topical) - A framework for modeling conversations using the Topics pattern.

## Language Generation

## Language Translation
- [botbuilder-translate](https://www.npmjs.com/package/botbuilder-translate) - A piece of middleware that will automatically translate incoming and outgoing messages. The developer has the ability to provide their own conversation logic for managing the users switching of language. 

## Language Understanding

- [botbuilder-ai](https://github.com/Microsoft/botbuilder-js/blob/master/doc/botbuilder-ai/classes/botbuilder_ai.luisrecognizer.md) - Contains an intent recognizer for calling the LUIS service.
- [@microsoft/recognizers-text-suite](https://github.com/Microsoft/Recognizers-Text) - A suite of entity recognizers which can be used to recognizes things like dates and numbers in a users reply to a prompt.

## Memory 

- [botbuilder-azure](https://github.com/Microsoft/botbuilder-js/blob/master/doc/botbuilder-azure/README.md) - Contains classes for persisting a bots state to Azure services like Table Storage.
- [botbuilder-node](https://github.com/Microsoft/botbuilder-js/blob/master/doc/botbuilder-node/classes/botbuilder_node.filestorage.md) - Contains a storage provider for persisting a bots state to disk.


## Middleware

- [botbuilder-filter](https://github.com/ryanvolum/botbuilder-filter) - A BotBuilder v4 extension for filtering middleware using a developer-defined predicate.
- [botbuilder-timeoutwarning-middleware](https://www.npmjs.com/package/botbuilder-timeoutwarning-middleware) - Monitors incoming request to make sure they're not taking longer then 10 seconds and logs a warning if they are.
- [botbuilder-toybox-middleware](https://github.com/Stevenic/botbuilder-toybox/wiki/Middleware) - A collection of useful middleware for your bot.


## Other

- [botbuilder-ai](https://github.com/Microsoft/botbuilder-js/tree/master/doc/botbuilder-ai) - Contains classes for calling Microsoft services like Bing Search and the Translator Text API.

