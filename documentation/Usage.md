Previous: [[Installation]] | Next: [[Customization]]

------

Core functionality is added to your application using the `modal` controller. The `modal` controller is injected into all your application's controllers giving you easy access to new public methods.

- [Rendering a simple modal](#rendering-a-modal)
- [Rendering a more advanced modal](#rendering-a-more-advanced-modal)
- [Removing a modal](#rendering-a-modal)

For a full list of the new methods and properties added to your appliation see the [[API]].

## Rendering a Modal

First, make sure you've added the `modal` outlet to your template(s):

```hbs
// templates/application.hbs
{{outlet 'modal'}}
```

The simplest way to render a modal is by calling `showModal()` from any controller. `showModal` accepts a single argument, which may be a string or an object depending on your use case.

To render a modal in the current context (the route's controller) pass a template name as a string. The template will be rendered inside the `modal` view. For example:

```js
// controllers/index.js
import Em from 'ember';

export default Em.ObjectController.extend({

  actions: {
    confirm: function() {
      this.showModal('confirm-choice');
    }
  }

});
```

This is essentially equivalent to another part of your route's template - just seperated visually - and you can bind properties in your template as if it was the same template.

If you want more control over the context in which a modal is rendered, you can pass an combination of `template`, `controller`, and `model` as an object to the `showModal()` method. For example:

```js
// controllers/index.js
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

Inside your chosen template, the model is acessible as follows:

```
// templates/confirm-choice.hbs

{{#with modal.model}}
  {{name}} // Mike
  {{id}} // 4
{{/with}}
```

Please note, `model` is **not** set as the model on the specified controller. This gives you more flexibility over how you handle data without overriding the controller's existing content.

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
// controllers/index.js
import Em from 'ember';

export default Em.ObjectController.extend({

  doSomeSetup: function() {
    this.set('modal.controllerName', 'form');
  }
});

Multple properties can be set as follows:

```js
// controllers/index.js
import Em from 'ember';

export default Em.ObjectController.extend({

  doSomeSetup: function() {
    this.get('modal').setProperties({
      controllerName', 'form',
      outlet: 'backup-modal',
      model: this.get('content')
    });
  }
});
```

Once you have setup your modal as desired you must call `this.get('modal').show()` to render it with the correct properties. For example:

```js
// controllers/index.js
import Em from 'ember';

export default Em.ObjectController.extend({

  doSomeSetup: function() {
    var modal = this.get('modal');

    // Set the properties...
    modal.setProperties({
      controllerName', 'form',
      outlet: 'backup-modal',
      model: this.get('content')
    });

    // ... Then render the modal
    modal.show();
  }
});
```

See [[customization|Customization]] for more details.

## Removing a Modal

There are two ways to remove a modal, depending on your situation:
1. [From a controller](#from-a-controller)
2. [From a view](#from-a-view)

### From a Controller

To close the modal from any controller call `this.get('modal').close()`.

This is the most common way of closing a modal. For example, you will handle the user's response from some modal UI, save the response in the controller, and then close the modal *only* after a succesful save. For example:

```
// controllers/some-form.js
import Em from 'ember';

export default Em.ObjectController.extend({

  save: function() {
    var _this = this;

    // Do required task before closing modal
    _this.get('content').save().then(function() {
      // Then clsoe modal
      _this.get('modal').close();
    }, function(xhr) {
      // Else, keep modal open and show user the error
    });
  }

});
```

Another use case might be using a modal to offer the user a choice between two different routes for navigation. In this situation, you might want to close the modal when the new route has begun loading and not before that point.

```
// route/some-new-route.js
import Em from 'ember';

export default Em.Route.extend({

  // Close the modal that was opened in a previous route.
  setupController: function(controller, model) {
    this._super(controller, model);
    controller.get('modal').close();
  }

});
```

### From a View

You may close a modal from inside any view or template by sending the `closeModal` action. The close `modalAction` just proxies the method of closing from the controller.

This is a very common way of closing a modal from the modal layout or template. If you have a close button in your template, you can use this action. For example:

```
// templates/some-form.hbs
<button {{action 'closeModal'}}>Close</button>
```

The closeModal action accepts no arguments.

If you want to do some other handling as well as closing the modal then you should probably write a custom action that closes the modal from your controller. For example:

```
// templates/some-form.hbs
<button {{action 'continue'}}>Continue</button>
<button {{action 'closeModal'}}>Close</button>
```

And then in your controller:

```
// controllers/some-form.js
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

------

Previous: [[Installation]] | Next: [[Customization]]
