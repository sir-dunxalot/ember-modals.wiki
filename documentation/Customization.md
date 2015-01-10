Previous: [[Usage]] | Next: [[Styling]]

------

This addon is built to be highly customizable. It's main function is providing a simple API for you to manage modals in your JS whilst getting out of the way for styling and templating, allowing you to match your styleguide and mockups precisely.

- [Changing core functionality](#changing-core-functionality)
- [Animations](#animations)

## Changing Core Functionality

As was mentioned in [[usage|Usage]], the easiest way to render modals is using the `showModal()` helper function in any controller. However, you can set several properties programatically.

The `modal` controller is injected into all your application's controllers and set as the `modal` property. Thus, calling `this.get('modal')` from any controller returns the singleton modal controller.

On `modal` property, you can customize the following properties:

- `controllerName` (see warning)
- `model` (see warning)
- `outlet`
- `templateName` (see warning)
- `transitionDuration`
- `viewName`

**Warning**: All properties will be applied to the next modal rendered when you use `show()`. Modals that are already rendered when you change one of the above properties will not be affected. Thus, you can actually render two completely different looking modals in different outlets and show them at the same time. However, this also means that the property values persist from modal to modal. **`showModal()` clears the previously set values and, therefore, it is the recommended way to change `controllerName`, `model`, and `templateName`, as covered in [[usage|Usage]].**


### outlet

`outlet` is the name of the outlet you will render the modal into. To change the default value, extend the modal controller in your app:

```js
// app/controllers/modal.js

import ModalController from 'ember-modals/controllers/modal';

export default ModalController.extend({
  outlet: 'anotherName' // New default
});
```

**warning**: Changing `outlet` whilst another modal is already rendered in the DOM may result in unexpected behaviour. For best performance, change `outlet` after all existing modals have been closed.

Property | Value
---------|--------
name     | transitionDuration
type     | String
default  | 'modal'

### transitionDuration

`transitionDuration` is the fallback duration of the modal's hide/show animation. If you set a css transition on the `.modal` element, that transition duration will automatically be identified in the `modal` view, overriding this value. Hence, it is a fallback unless you use JS for your modal animations.

```js
// app/controllers/modal.js

import ModalController from 'ember-modals/controllers/modal';

export default ModalController.extend({
  transitionDuration: 750
});
```

Property | Value
---------|--------
name     | outlet
type     | String
default  | 'modal'

### viewName

`viewName` is the name of the view to used to render your template inside. This defaults to the application's `modal` view. You can change the `viewName` default as follows:

```js
// app/controllers/modal.js

import ModalController from 'ember-modals/controllers/modal';

export default ModalController.extend({
  viewName: 'another-view' // New default
});
```

In most cases you will probably want to change the `modal` view's functionality rather than override the `viewName`. To do this just extend this addon's modal view as follows (at the correct file path):

```js
// app/views/modal.js

import ModalView from 'ember-modals/views/modal';

export default ModalView.extend({
  overlayClassName: 'fullscreen' // Overrides the modal view's default value of 'overlay'
});
```

------

If you just want to change the layout that wraps the modal you don't have to extend the `modal` view. Simply specify a different template at the correct path:

```hbs
{{!--app/templates/modal.hbs--}}

<div class="modal_wrapper-alt">
  <section class="modal">
    <button class="close-alt" {{action 'closeModal'}}>Close</button>
    {{yield}}
  </section>
</div>
```

You can reference the addon's original template files (located at `app/templates/`) for more info. You **must** remember to include `{{yield}}` in your template because it will be used as the `modal` view's `layout`.

------

If you want to use multiple views for different modals, it is reccomended you extend this addon's modal view in a view with a different name:

```js
// app/views/other-modal-view.js

import ModalView from 'ember-modals/views/modal';

export default ModalView.extend({
  // Functionality different to a regular modal here
});
```

Then, from any controller, set the modal's `viewName` before calling `show()`. For example:

```js
// app/controllers/some-route.js

import Em from 'ember';

export default Em.ObjectController.extend({

  setupModal: function() {
    this.set('modal.viewName', 'other-modal-view');
    this.showModal('some-template'); // Renders some-template in other-modal-view, which extends modal-view
  }

});
```

If you want your next modal to use the default modal view, remember to reset `modal.viewName` before calling `show()`.

**Warning**: If the view specified by `viewName` does not extend `modal-view` you are responsible for handling showing and closing functionality - you should use this addon's `addon/views/modal.js` for reference.

Property | Value
---------|--------
name     | viewName
type     | String
default  | 'modal'

------

## Animations

Depending on your required browser support, you may use CSS transitions/animations, JavaScript animations, or a combination of both (e.g. a fallback for IE8 and IE9).

If you're just using CSS animations then you shouldn't have to customize your modals. Just note that, if your main transition or animation runs an element other than `.modal` you will need to change `setTransitionDuration()` method in the `modal` view to identify the correct CSS transition duration to sync your CSS and JS transition durations.

Multiple hooks are available for you to animation the overlay and modal. See [[styling|Styling]] for more information.

### JS animations

To add JS animations to your modal (whether as a fallback or not), you should extend the `modal` view's `show()` and `hide()` methods whilst calling `this._super()`. For example:

```js
// app/views/modal.js

import ModalView from 'ember-addons/views/modal';

export default ModalView.extend({

  hide: function() {
    this._super();
    this.$().slideUp(this.get('transitionDuration'));
  },

  show: function() {
    this._super();
    this.$().slideDown(this.get('transitionDuration'));
  },

});
```

**Warning**: If you do not call `_super()` you will get unexpected behaviour and it will make upgrading your version of `ember-modals` a little harder.

------

You might, for example, decide to detect CSS transitions using Modernizr and supply a JS fallback animation using Velocity.js for older browsers. In this case you would do something like:

```js
// app/views/modal.js

import ModalView from 'ember-addons/views/modal';

export default ModalView.extend({

  show: function() {
    this._super(); // Make sure properties get set

    if (!Modernizr.csstransitions) {
      this.$().velocity('slideDown', this.get('transitionDuration'));
    }

  },

});
```

And then set the transitionDuration for older browsers who won't allow the modal view to detect CSS transition durations:

```js
// app/controllers/modal.js

import ModalController from 'ember-addons/controllers/modal';

export default ModalController.extend({
  transitionDuration: 1000
});
```

`this.$()` references the modal view element, which is the overlay by default.

A number of animations are included with this addon and may be optionally imported into your application for plug-and-play functionality. These do not support IE9 and below. See [[styling|Styling]] for more information.

------

Previous: [[Usage]] | Next: [[Styling]]
