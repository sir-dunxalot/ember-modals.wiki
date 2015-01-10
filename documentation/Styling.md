Previous: [[Options]]

------

## Contents
- [Introduction](#introduction)
- [Styling the queue](#the-queue)
- [Styling messages](#messages)
- [The SASS](#sass)


## Introduction

Currently, styling is left up to you. Notify's class names follow a [BEM-like syntax](http://www.smashingmagazine.com/2012/04/16/a-new-front-end-methodology-bem/) but don't worry - it's easy to understand and integrate with non-BEM stylesheets if you write CSS in a different way.

It goes without saying that you should probably be using SASS (or LESS).

The general format for classes:

```scss
.classPrefix_thing-modifier // Modifier is based on the current message type
```

For more information about the [[classPrefix please see here|Options]]. If you change the default `classPrefix` then you must replace 'flash' with whatever value you set throughout the following examples.

Notify is made up of two components, each with their own selectors you can hook onto:

1. The queue: `{{message-queue}}`
2. The message: `{{flash-message}}`


## The queue

By default, the message queue will have the following class:

```scss
.flash
```

When you push a message to the queue, the type of the current message will be appended to the queue's class as a modifier. For example:

```scss
// this.flashMessage('success', 'Congratulations!');
.flash-success

//this.flashMessage('whoops', 'Uh oh!');
.flash-whoops
```

When the queue is empty the class will rest itself to the default, `.flash`.

Note that the current message type is a *modifier* on the `.flash` class.


## Messages

Each message is a definition list (`<dl>`) containing the message type (`<dt>`) and message content (`<dd>`). You can checkout the [message template here](https://github.com/sir-dunxalot/ember-flash-messages/blob/master/app/templates/components/flash-message.hbs) but this is the rough structure:

```hbs
<dl {{bind-attr class='messageClass'}}>

  <dt {{bind-attr class='typeClass'}}>
    {{#if iconClass}}
      <span {{bind-attr class="iconClass"}}></span>
    {{/if}}

    <span data-test="flash-type">{{type}}</span>
  </dt>

  <dd {{bind-attr class='contentClass'}}>
    {{content}}
  </dd>

</dl>
```

By default, each message will have the following class structure:

```scss
.flash_message-type
```

For example:

```scss
// this.flashMessage('success', 'Congratulations!');
.flash_message-success

//this.flashMessage('error', 'Uh oh!');
.flash_message-error
```

Note that the message type is a *modifier* on the `.flash_message` class.

Each message contains two main elements:
- The type element
- The content element


### Type element

The type element is a definition term `<dt>` that contains the message type (usually hidden) and an empty icon element you can hook onto.

The type element has a **static** class (aka it doesn't change based on the current message type):

```scss
.flash_type
```

Inside this element are two `<span>` elements
- Message type with class `.hidden`
- Icon with class modifier: `.icon-type`

You can use these selectors in your stylesheets to make your notifications user-friendly.

### Content element

The content element is a definition `<dd>` that contains the message content.

The content element has a **static** class (aka it doesn't change based on the current message):

```scss
.flash_content
```

## SASS

### Mixins

You can use the following mixin to select all classes beginning with a modifier.

```scss
// styles/mixins.scss
@mixin mod($class_begins_with) {
  *[class*="#{$class_begins_with}-"] {
    @content;
  }
}
```

Then you'll use the mixin in your stylesheets to extend the base class and, after that, add styling for each individual modifier. For example, if you want to change the background color of each message you'd do something like this:

```scss
.flash_message {
  width: 100%;
  background-color: white; // Default
}

@include mod(flash_message) {
  @extend .flash_message;
}

.flash_message-success {
  background-color: green; // Overrides default
}

.flash_message-error {
  background-color: red; // Overrides default
}
```

Note that `success` and `error` are *modifiers* on the `.flash_message` base class. You can use this approach with any Ember Flash Messages class containing a hyphen - the text after the hyphen is to modifier.


### Selector Structure

Given the above information, your SASS will look something like:

```scss
.flash-type {
  .flash_message-type {
    .flash_type { // Static class
      .icon-type {

      }
    }

    .flash_content { // Static class

    }
  }
}
```

------

Previous: [[Options]]
