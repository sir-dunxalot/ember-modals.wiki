Previous: [[Installation]] | Next: [[Options]]

------

Core functionality is added to your application using the `modal` controller. The `modal` controller is injected into all your application's controllers giving you easy access to new public methods.

- [Rendering a simple modal](#rendering-a-modal)
- [Rendering a more advanced modal](#rendering-a-more-advanced-modal)
- [Removing a modal](#rendering-a-modal)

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

Please note, `model` is not actually set as the model on the controller, allowing you more flexibility over how you handle data without overriding the controller's existing content.

## Rendering a More Advanced Modal

Should you wish to have even more control over the rendering of a modal, you can set the following properties from any controller:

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

## Removing a Modal

------

Previous: [[Installation]] | Next: [[Options]]
