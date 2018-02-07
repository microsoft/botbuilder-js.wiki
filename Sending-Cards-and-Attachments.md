The v4 SDK includes new [MessageStyler](/Microsoft/botbuilder-js/tree/master/doc/botbuilder/classes/botbuilder.messagestyler.md) and [CardStyler](/Microsoft/botbuilder-js/tree/master/doc/botbuilder/classes/botbuilder.cardstyler.md) classes that are designed to ease the task of sending rich messages to the user. Both classes are task oriented and designed to be used in concert. 

- [Sending an Image](#sending-an-image)
- [Sending a HeroCard with Buttons](#sending-a-herocard-with-buttons)
- [Sending a Carousel of Cards](#sending-a-carousel-of-cards)
- [Sending Suggested Actions](#sending-suggested-actions)

### Sending an Image
To send the user a single piece of content like an image or a video you can use the [MessageStyler.contentUrl()](/Microsoft/botbuilder-js/tree/master/doc/botbuilder/classes/botbuilder.messagestyler.md#static-contenturl) method:

```JavaScript
const { MessageStyler } = require('botbuilder');

const message = MessageStyler.contentUrl('http://example.com/sample.jpg', 'image/jpeg');

context.reply(message);
```

### Sending a HeroCard with Buttons
We can use the [CardStyler.heroCard()](/Microsoft/botbuilder-js/tree/master/doc/botbuilder/classes/botbuilder.cardstyler.md#herocard-1) method in conjunction with the [MessageStyler.attachment()](.//botbuilder/classes/botbuilder.messagestyler.md#attachment) method to compose a message with a hero card and button:

```JavaScript
const { MessageStyler, CardStyler } = require('botbuilder');

const message = MessageStyler.attachment(
    CardStyler.heroCard(
        'White T-Shirt',   // cards title 
        ['https://example.com/whiteShirt.jpg'],   // cards image(s)
        ['buy']   // cards button(s)
     )
);

context.reply(message);
```

It's worth noting that the `messages` and `attachments` returned by the `MessageStyler` and `CardStyler` classes respectively, are just ordinary JSON objects so you can easily manipulate them to add additional properties after the fact. 

### Sending a Carousel of Cards
The [MessageStyler.carousel()](/Microsoft/botbuilder-js/tree/master/doc/botbuilder/classes/botbuilder.messagestyler.md#carousel) method makes it easy to send a list of cards to the user that can be flipped through as a carousel. A similar [MessageStyler.list()](/Microsoft/botbuilder-js/tree/master/doc/botbuilder/classes/botbuilder.messagestyler.md#list) method sends the same set of cards as a list instead:

```JavaScript
const { MessageStyler, CardStyler } = require('botbuilder');

const message = MessageStyler.carousel([
  CardStyler.heroCard('title1', ['imageUrl1'], ['button1']),
  CardStyler.heroCard('title2', ['imageUrl2'], ['button2']),
  CardStyler.heroCard('title3', ['imageUrl3'], ['button3'])
]);

context.reply(message);
```

### Sending Suggested Actions
The [MessageStyler.suggestedActions()](/Microsoft/botbuilder-js/tree/master/doc/botbuilder/classes/botbuilder.messagestyler.md#suggestedactions) returns a message containing a list of suggested actions (aka "quick replies") that will be shown to the user for a single turn of conversation:

```JavaScript
const { MessageStyler, CardStyler } = require('botbuilder');

const message = MessageStyler.suggestedActions(['red', 'green', 'blue']);
message.text = `Which color would you like that in?`; 

context.reply(message);
```
