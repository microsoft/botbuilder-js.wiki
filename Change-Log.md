
# Change Log
This page provides a detailed list of all pull requests that went into a given release 

## V4.2.0 

## Monitoring, Telemetry and Analytics
- Add AppInsights package into build publish step [[PR 688]](https://github.com/Microsoft/botbuilder-js/pull/688)
- Add user agent header to LUIS [[PR 677]](https://github.com/Microsoft/botbuilder-js/pull/677)
- Add BotTelemetry instrumentation and utilities [[PR 662]](https://github.com/Microsoft/botbuilder-js/pull/662)
- Fix require of cls-hooked [[PR 689]](https://github.com/Microsoft/botbuilder-js/pull/689)
- Add console.error for async TranscriptLogger.logActivity() impl in TranscriptLoggerMiddleware [[PR 669]](https://github.com/Microsoft/botbuilder-js/pull/669)

> note breaking change 
- [Breaking Change] change PagedResult and TranscriptInfo to interfaces [[PR 664]](https://github.com/Microsoft/botbuilder-js/pull/664)

## Language (LUIS, Recognizers, QnA)
- QnAMaker - Add getAnswers(), fix options in constructor, add metadata, create queryQnaMakerService() [[PR 683]](https://github.com/Microsoft/botbuilder-js/pull/683)
- Role instead of entity type as property name in composites. [[PR 622]](https://github.com/Microsoft/botbuilder-js/pull/622)

## Prompts and Dialogs
- Fix confirm prompt when invalid locale used with number selection [[PR 654]](https://github.com/Microsoft/botbuilder-js/pull/654)
- ActivityPrompt wasn't using retryPrompt if specified. [[PR 673]](https://github.com/Microsoft/botbuilder-js/pull/673)

## State and Storage
- Add overloads to BotStatePropertyAccessor.get() [[PR 647]](https://github.com/Microsoft/botbuilder-js/pull/647)
- Clear state fix [[PR 636]](https://github.com/Microsoft/botbuilder-js/pull/636)
- Correct NO_KEY messages in State classes for issue #610 [[PR 631]](https://github.com/Microsoft/botbuilder-js/pull/631)
- Added BotState.delete() method and tests [[PR 679]](https://github.com/Microsoft/botbuilder-js/pull/679)

## Connectors and Adapters
- Update model_fixes.js to set CardAction.channelData as an optional property [[PR 659]](https://github.com/Microsoft/botbuilder-js/pull/659)
- Updates to validate emulator JWT tokens from US Gov [[PR 638]](https://github.com/Microsoft/botbuilder-js/pull/638)
- Update swagger to 10/30 snapshot [[PR 601]](https://github.com/Microsoft/botbuilder-js/pull/601)
- Add getReplyConversationReference [[PR 657]](https://github.com/Microsoft/botbuilder-js/pull/657)

## Engineering (Build, Automation, Tests)
- Improve swagger-generation process for bf-connector & bf-schema libraries [[PR 666]](https://github.com/Microsoft/botbuilder-js/pull/666)
- Lock internal dependencies to patch version [[PR 656]](https://github.com/Microsoft/botbuilder-js/pull/656)
- Fixes #640 - Use of deprecated methods causing Warnings during build [[PR 653]](https://github.com/Microsoft/botbuilder-js/pull/653)
- Pin ms-rest-js and ms-rest-azure-js in botframework-connector and botframework-schema [[PR 644]](https://github.com/Microsoft/botbuilder-js/pull/644)
- Add channelService to endpoint service of bot configuration file [[PR 633]](https://github.com/Microsoft/botbuilder-js/pull/633)
- Mime: Update to 1.4.1 for security vulnerability [[PR 616]](https://github.com/Microsoft/botbuilder-js/pull/616)
- Fix auth tests that were using expired tokens [[PR 650]](https://github.com/Microsoft/botbuilder-js/pull/650)
- Remove request dependency from botframework-connector library [[PR 619]](https://github.com/Microsoft/botbuilder-js/pull/619)

## General
- Add await to showTypingMiddleware call to sendActivity [[PR 672]](https://github.com/Microsoft/botbuilder-js/pull/672)
- Correct improper use of await in function declarations [[PR 617]](https://github.com/Microsoft/botbuilder-js/pull/617)

## V4.1.0
Detailed merged pull-requests that went into 4.1.0

### Storage providers 
 - update CosmosDbStorage and CosmosDbKeyEscape [[PR 561]](https://github.com/Microsoft/botbuilder-js/pull/561)
 - Fixes and Updates to the CosmosDB Storage Provider [[PR 556]](https://github.com/Microsoft/botbuilder-js/pull/556)
 - Fix #547: don't use select * in queries [[PR 553]](https://github.com/Microsoft/botbuilder-js/pull/553)

### Language (LUIS, Recognizers, QnA)
 - Add getEndpoint to ILuisService definition [[PR 549]](https://github.com/Microsoft/botbuilder-js/pull/549)
 - use object spread instead of explicit assigns in LuisRecognizer [[PR 530]](https://github.com/Microsoft/botbuilder-js/pull/530)
 - Change Dutch translation in confirmPrompt ('niet' to 'nee') [[PR 528]](https://github.com/Microsoft/botbuilder-js/pull/528)

### Prompts and Dialogs
 - fix ConfirmPrompt and Prompt.appendChoices() bugs, add tests [[PR 537]](https://github.com/Microsoft/botbuilder-js/pull/537)
 - temporarily disable AuthHeader tests to stop build breaks, #533 [[PR 534]](https://github.com/Microsoft/botbuilder-js/pull/534)
 - updated supportsSuggestedActions() for directline & webchat [[PR 529]](https://github.com/Microsoft/botbuilder-js/pull/529)
 - update ChoiceFactory.toChoices to fill in partial Choice.actions [[PR 511]](https://github.com/Microsoft/botbuilder-js/pull/511)
 - add ActivityPrompt and ChoicePrompt tests [[PR 496]](https://github.com/Microsoft/botbuilder-js/pull/496)
 - Fix activity timestamp string to Date. [[PR 505]](https://github.com/Microsoft/botbuilder-js/pull/505)

### Connectors, Adapters, middleware
 - botframework-connector auth test cleanup [[PR 557]](https://github.com/Microsoft/botbuilder-js/pull/557)
 - Cleaned up adapter [[PR 544]](https://github.com/Microsoft/botbuilder-js/pull/544)
 - Bugfix BotFrameworkAdapter.createConversation [[PR 535]](https://github.com/Microsoft/botbuilder-js/pull/535)
 - Prevents overwriting the state using AutoSaveState middleware [[PR 516]](https://github.com/Microsoft/botbuilder-js/pull/516)
  - use apply() instead of loops in AutoSaveStateMiddleware, add test [[PR 497]](https://github.com/Microsoft/botbuilder-js/pull/497)
 - Add ShowTypingMiddleware [[PR 507]](https://github.com/Microsoft/botbuilder-js/pull/507)

 ### Engineering (Build, Automatio, Tests) 
 - delete deprecated Generator code [[PR 550]](https://github.com/Microsoft/botbuilder-js/pull/550)
 - Update Travis Yaml file to pickup MyGet key from Travis variable [[PR 543]](https://github.com/Microsoft/botbuilder-js/pull/543)
 - add number test for ChoicePrompt [[PR 532]](https://github.com/Microsoft/botbuilder-js/pull/532)
 - add tests for BotFrameworkAdapter methods [[PR 526]](https://github.com/Microsoft/botbuilder-js/pull/526)
 - add more tests for choicePrompt and related code [[PR 521]](https://github.com/Microsoft/botbuilder-js/pull/521)
 - Add ComponentDialog, DialogSet, WaterfallDialog and WaterfallStepContext tests [[PR 514]](https://github.com/Microsoft/botbuilder-js/pull/514)
 - Fix npm packages vulnerabilities in Tools [[PR 512]](https://github.com/Microsoft/botbuilder-js/pull/512)
 - Apply tslint rules to all files [[PR 510]](https://github.com/Microsoft/botbuilder-js/pull/510)
 - Fix npm packages vulnerabilities in Generator [[PR 509]](https://github.com/Microsoft/botbuilder-js/pull/509)
 - Update dependencies to latest versions [[PR 500]](https://github.com/Microsoft/botbuilder-js/pull/500)
 - add more tests for State classes and CardFactory [[PR 498]](https://github.com/Microsoft/botbuilder-js/pull/498)
 - Fix npm package vulnerabilities in botframework-connector [[PR 494]](https://github.com/Microsoft/botbuilder-js/pull/494)
 - Use package-lock.json version [[PR 493]](https://github.com/Microsoft/botbuilder-js/pull/493)
 - Use npmjs instead of myget in package-lock.json [[PR 492]](https://github.com/Microsoft/botbuilder-js/pull/492)
 - Add missing botbuilder-core/package-lock.json [[PR 491]](https://github.com/Microsoft/botbuilder-js/pull/491)
 - Add missing botbuilder-azure/package-lock.json [[PR 490]](https://github.com/Microsoft/botbuilder-js/pull/490)
 - Fix npm package vulnerabilities in botbuilder-ai [[PR 489]](https://github.com/Microsoft/botbuilder-js/pull/489)
 - Fix npm package vulnerabilities in botbuilder [[PR 488]](https://github.com/Microsoft/botbuilder-js/pull/488)
 - Update the inline reference docs for botbuilder-ai [[PR 486]](https://github.com/Microsoft/botbuilder-js/pull/486)
 - Fix vulnerability in base64url before 3.0.0 [[PR 485]](https://github.com/Microsoft/botbuilder-js/pull/485)
 - Fix for working with ServerlessFramework [[PR 503]](https://github.com/Microsoft/botbuilder-js/pull/503)
  - BotRecipe.fromJSON to use default values if arg doesn't have expected values, add BotRecipe tests [[PR 501]](https://github.com/Microsoft/botbuilder-js/pull/501)