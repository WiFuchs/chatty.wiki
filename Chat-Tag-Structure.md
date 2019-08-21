Chatty is a jQuery add-on that creates a chatbot-like experience from a json question format.

## Tag types

There are two categories of tags. `input` tags collect user input, while `msg` tags display a message, and then advance to the next tag after a time delay.

### Common Options

```javascript
{
    submitBarStyle: "hide", //Adds class to submit bar. Supported options are "hide", "full-submit", customization possible.
    content: function() {
            return '<div>I am additional content!</div>';
        }
}
```

* `submitBarStyle` adds a class to the Submit Bar at the bottom of the chatbox. Supported classes are `hide`, `full-submit` and no value (default). Customization possible through different classes

* `content` is any function that returns a string with additional content to be rendered in the chat message. Content functions can be async, think retrieving data from a slow api. If the `showLoader` option is also set to `true`, a loading icon will display while the content function renders the additional content.

* `delay` is how long to wait, in milliseconds, before showing the next message. This is typically only relevant for `"chat-msg"` tags, but is supported for all.

* `optional` determines if user input is required or not.


### The Message Tag

In the message tag, only the `type` and `"chat-msg"` fields are required. The rest are optional.

```javascript
{
    type: "msg",
    "chat-msg": "Welcome to Chatty!"
    //Plus any additional options listed above
}
```

### The Input Tag

There are four types of input tag: `checkbox`, `text`, `radio`, and `custom`. They are very similar to their HTML counterparts, with the exception of `custom`. See [the jsFiddle](https://jsfiddle.net/wfuchs/6svdqpce/29) for working examples of all of them.

```javascript
{
    type: "input",
    tag: "radio",
    name: "beds",
    "chat-msg": "Hi, I can help you find an apartment. How many bedrooms are you looking for?",
    children: [
        {
            value: "v1",
            text: "version one",
            subtext: "better version"
        }
        {
            value: "v2",
            text: "version two",
            subtext: "Unstable!!"
        }
    ],
    placeholder: "Type to filter the list",
},
```