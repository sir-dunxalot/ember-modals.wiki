Previous: [[Installation]] | Next: [[Customization]]

------

Core functionality is added to your application using the `modal` controller. The `modal` controller is injected into all your application's controllers giving you easy access to new public methods throughout your application.

- [Rendering a simple modal](#rendering-a-modal)
- [Rendering a more advanced modal](#rendering-a-more-advanced-modal)
- [Removing a modal](#rendering-a-modal)

For a full list of the new methods and properties added to your appliation see the [[API]].

## Rendering a Modal

First, make sure you've added the `modal` outlet to your template(s):

```hbs
{{!--app/templates/application.hbs--}}

{{outlet}}
{{outlet 'modal'}}
```

The simplest way to render a modal is by calling `showModal()` from any controller. `showModal` accepts a single argument, which may be a string or an object depending on your use case.

To render a modal in the current context (the route's controller) pass a **template name** as a string. The template will be rendered inside the `modal` view. For example, if we were to call `showModal` from inside an action:

```js
// app/controllers/some-controller.js

import Em from 'ember';

export default Em.ObjectController.extend({

  actions: {
    confirm: function() {
      this.showModal('confirm-choice');
    }
  }

});
```

In the above example, `app/templates/confirm-choice` will be rendered inside the `modal` view. This is essentially an extension of your current route's template - just seperated visually - and you can bind properties in the `confirm-choice` template as if it was the route's template.

------

If you want more control over the context in which a modal is rendered, you can pass an combination of `template`, `controller`, and `model` as an object to the `showModal()` method. For example:

```js
// app/controllers/some-controller.js

import Em from 'ember';

export default Em.ObjectController.extend({
  currentChoice: Em.Object.create({
    name: 'Mike',
    id: 4
  }), // Some object

  actions: {
    confirm: function() {
      this.showModal({
        template: 'confirm-choice', // String
        controller: 'form', // String
        model: this.get('currentChoice') // Object
      });
    }
  }

});
```

Inside your chosen template, the model you pass is accessible as follows:

```hbs
{{!--app/templates/confirm-choice.hbs--}}

{{#with modal.model}}
  {{name}} // Mike
  {{id}} // 4
{{/with}}
```

Please note, `model` is **not** set as the model on the specified controller - it's set as the model on the modal controller. This gives you more flexibility over how you handle data without overriding the current route's controller's existing content.

## Rendering a More Advanced Modal

Should you wish to have *even more* control over the rendering of a modal, you can set the following properties from any controller:

```js
modal.controllerName // String
modal.model // Object
modal.outlet // String
modal.templateName // String
modal.viewName // String
```

A single property can be set as follows:

```js
// app/controllers/some-controller.js

import Em from 'ember';

export default Em.ObjectController.extend({

  doSomeSetup: function() {
    this.set('modal.controllerName', 'form');
  }
});
```

Multiple properties can be set as follows:

```js
// app/controllers/some-controller.js

import Em from 'ember';

export default Em.ObjectController.extend({

  doSomeSetup: function() {
    this.get('modal').setProperties({
      controllerName, 'form',
      outlet: 'backup-modal',
      model: this.get('content')
    });
  }
});
```

Once you have setup your modal as desired you must call `this.get('modal').show()` to render it with the correct properties. For example:

```js
// app/controllers/some-controller.js

import Em from 'ember';

export default Em.ObjectController.extend({

  doSomeSetup: function() {
    var modal = this.get('modal');

    // Set the properties...
    modal.setProperties({
      templateName: 'confirm-choice'
      controllerName, 'form',
      outlet: 'backup-modal',
      model: this.get('content')
    });

    // ... Then render the modal
    modal.show();
  }
});
```

In the above example, `app/templates/confirm-choice` will be rendered inside the `modal` view (the default) with the `form` controller. The template will have access to `model` using `{{modal.model.someProperty}}` and the whole thing will be inserted into the `backup-modal` outlet in the application template.

See [[customization|Customization]] for a better look at customizing the `modal` controller's properties - and what not to do.

------

## Removing a Modal

There are two ways to remove a modal, depending on your situation:

1. [From a controller](#from-a-controller)
2. [From a view](#from-a-view)

### From a Controller

To close the modal from any controller call `this.get('modal').close()`.

This is the most common way of closing a modal. For example, you will handle the user's response from some modal UI, save the response in the controller, and then close the modal *only* after a succesful save. For example:

```js
// app/controllers/some-form.js

import Em from 'ember';

export default Em.ObjectController.extend({

  save: function() {
    var _this = this;

    // Do required task before closing modal
    _this.get('content').save().then(function() {
      // Then close modal
      _this.get('modal').close();
    }, function(xhr) {
      // Else, keep modal open and show user the error
    });
  }

});
```

Another use case might be using a modal to offer the user a choice between two different routes for navigation. In this situation, you might want to close the modal when the new route has begun loading and not before that point. So, in the route being transitioned to, you can do:

```js
// app/route/some-new-route.js

import Em from 'ember';

export default Em.Route.extend({

  // Close the modal that was opened in a previous route.
  setupController: function(controller, model) {
    this._super(controller, model); // Default route functionality
    controller.get('modal').close();
  }

});
```

### From a View

You may close a modal from inside any view or template by sending the `closeModal` action. The close `modalAction` just proxies the method of closing from the controller.

This is a very common way of closing a modal from the modal layout or template. If you have a close button in your template you can use this action. For example:

```hbs
{{!--app/templates/some-form.hbs--}}

<button {{action 'closeModal'}}>Close</button>
```

The `closeModal` action accepts no arguments.

If you want to do some other handling as well as closing the modal then you should probably write a custom action that closes the modal from your controller. For example:

```hbs
{{!--app/templates/some-form.hbs--}}

<button {{action 'continue'}}>Continue</button>
<button {{action 'closeModal'}}>Close</button>
```

And then in your controller:

```js
// app/controllers/some-form.js

import Em from 'ember';

export default Em.ObjectController.extend({

  actions: {
    continue: {
      this.doTheThing(); // Do whatever it is you need to do
      this.get('modal').close(); // Then close the mdoal
    }
  }

});
```

You may find it necessary to use promises and place the call to close the modal in the resolve callback.

Alternatively, in a view's method you can use Ember's `send()` method or just do `this.get('controller.modal').close()`.

------

Previous: [[Installation]] | Next: [[Customization]]
