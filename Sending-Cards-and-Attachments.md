# Message Factory 

The v4 SDK includes a new Microsoft.Bot.Builder.MessageFactory class, designed to ease the task of sending rich messages to the user. The class is task oriented.
The Message Factory allows you a set of utility functions to assist with the formatting of the various message types a bot can return.
`CardFactory` is often used along with the `MessageFactory` class that will return an attachment for an adaptive card with the appropriate contentType. Some examples below include the `CardFactory` class for a better understanding. 


Require `MessageFactory` from the botbuilder package. 
```javascript
const {MessageFactory} = require('botbuilder');
```


## Send a simple message

To send the user a message.

```javascript
const basicMessage = MessageFactory.text('Greetings from example message');
await context.sendActivity(basicMessage)
```

The text method along with all the methods in the MessageFactory accept optional parameters of **speak** and **inputHints**. See the Table of Contents below for a break down of each method and the parameters they accept. 



## A simple spoken message
> **NOTE**  
> If you are building a bot for a speech-enabled channel such as Cortana or Direct Line, you can construct messages that specify the text to be spoken by your bot. For those channels that do not support speach, the speach argument will be ignored. 


```javascript
const basicMessage = MessageFactory.text('This is the text that will be displayed.', 'This is the text that will be spoken.');
await context.sendActivity(basicMessage)
```

## A simple spoken message with hints 

You will first need to require `InputHints` from the botbuilder package.

```javascript
const {InputHints} = require('botbuilder');
```

The `inputHints` and `speak` parameters work together by adding richer messages to your bot. After adding the `speak` parameter you may choose to incorporate `inputHints` that can indicate whether your bot is **accepting**, **expecting**, or **ignoring** user input after the message is delivered to the client. For many channels, this enables clients to set the state of user input controls accordingly. For example, if a message's input hint indicates that the bot is ignoring user input, the client may close the microphone and disable the input box to prevent the user from providing input.

### Expecting Input

To indicate that your bot is awaiting a response from the user, set the message's input hint to `InputHints.ExpectingInput`. On many channels, this will cause the client's input box to be enabled and microphone to be open. The following code example creates a message that indicates the bot is expecting user input.

```javascript
const basicMessage = MessageFactory.text('This is the text that will be displayed.', 'This is the text that will be spoken.', InputHints.ExpectingInput);
await context.sendActivity(basicMessage)
```
### Accepting Input
To indicate that your bot is passively ready for input but is not awaiting a response from the user, set the message's input hint to `InputHints.AcceptingInput`. On many channels, this will cause the client's input box to be enabled and microphone to be closed, but still accessible to the user.
```javascript
const basicMessage = MessageFactory.text('This is the text that will be displayed.', 'This is the text that will be spoken.', InputHints.ExpectingInput);
await context.sendActivity(basicMessage)
```

### Ignoring Input
To indicate that your bot is not ready to receive input from the user, set the message's input hint to `InputHints.IgnorningInput`. On many channels, this will cause the client's input box to be disabled and microphone to be closed.
```javascript
const basicMessage = MessageFactory.text('This is the text that will be displayed.', 'This is the text that will be spoken.', InputHints.IgnoringInput);
await context.sendActivity(basicMessage)
```

*** 

## Sending suggested actions

You can also create a message that contains a list of suggested actions (also known as "quick replies") that will be shown to the user for a single turn of the conversation:

__Using suggestedActions() in a dialog will exit the dialog, a choicePrompt acts in a similar way but will continue the dialog__

```javascript
//  init message object
const basicMessage = MessageFactory.suggestedActions(['Option one', 'Option two', 'Option 3'], 'Please choose one option');

await context.sendActivity(basicMessage) // send the message
```

*** 

## Sending an attachment 

To send the user a single message that contains an attchment:

```javascript
// require CardFactory from botbuilder
const {CardFactory} = require('botbuilder');

//  init message object
const message = MessageFactory.attachment(
     CardFactory.heroCard(
          'White T-Shirt',
          ['https://example.com/whiteShirt.jpg'],
         ['buy']
    )
 );
await context.sendActivity(message) // send the message
```

*** 

## Sending attachments in a list format

To send the user a set of attachments using a list layout (attachments stacked ontop of one another):

```javascript
// require CardFactory from botbuilder
const {CardFactory} = require('botbuilder');

//  init message object
let messageWithCarouselOfCards = MessageFactory.list([
    CardFactory.heroCard('title1', ['imageUrl1'], ['button1']),
    CardFactory.heroCard('title2', ['imageUrl2'], ['button2']),
    CardFactory.heroCard('title3', ['imageUrl3'], ['button3'])
]);

await context.sendActivity(messageWithCarouselOfCards) // send the message

```

***

## Sending attachments in a carousel format
To send the user a set of attachments using a carousel layout (attachments side by side with the ability to scroll across):

```javascript
// require CardFactory from botbuilder
const {CardFactory} = require('botbuilder');

//  init message object
let messageWithCarouselOfCards = MessageFactory.carousel([
    CardFactory.heroCard('title1', ['imageUrl1'], ['button1']),
    CardFactory.heroCard('title2', ['imageUrl2'], ['button2']),
    CardFactory.heroCard('title3', ['imageUrl3'], ['button3'])
]);

await context.sendActivity(messageWithCarouselOfCards) // send the message
```


***

## Sending an image or video
To send the user a single piece of content like an image or a video, you can add an attachment to a message:

```javaScript
 // init message object
let imageOrVideoMessage = MessageFactory.contentUrl('imageUrl.png', 'image/jpeg')
      
await context.sendActivity(imageOrVideoMessage); // send the message
```

****


## Parameters Table of Contents
`actions` Array of card actions or strings to include. Strings will be converted to `messageBack` actions.<br />
`attachment` Adaptive card to include in the message.<br >
`attachments` Array of attachments to include in the message.<br >
`contentType` The MIME type of the image/video.<br >
`inputHint` (Optional) input hint for the message.<br >
`name` (Optional) Name of the image/video file.<br >
`speak` (Optional) SSML to include with the message.<br />
`text` (Optional) text of the message.<br />
`url` Url of the image/video to send.<br >




| Method              | Parameters                                                    |   
|---------------------|---------------------------------------------------------------|
|.text()              |  text<br >speak(optional)<br > inputHint(optional)                      |   
|.suggestedActions()  | actions<br > text(optional)<br > speak(optional)<br > inputHint(optional)    |   
|.attachment()        | attachment <br >text(optional) <br >speak(optional)<br > inputHint(optional) |
|.list()              | attachment <br >text(optional) <br >speak(optional)<br > inputHint(optional) |
|.carousel()          | attachmentss <br >text(optional) <br >speak(optional)<br > inputHint(optional) |
|.contentUrl()        | url <br > contentType <br > name(optional) <br > text(optional) <br > speak(optional) <br > inputHint(optional) |


