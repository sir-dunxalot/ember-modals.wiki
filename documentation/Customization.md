Previous: [[Usage]] | Next: [[Styling]]

------

This addon is built to be highly customizable. It's main function is providing a simple API for you to manage modals in your JS whilst getting out of the way for styling and templating, allowing you to match your styleguide and mockups precisely.

- [Changing core functionality](#changing-core-functionality)
- [Customizing the view](#customizing-the-view)
- [Animations](#animations)


## Changing Core Functionality

As was mentioned in [[usage|Usage]], the easiest way to render modals is using the `showModal()` helper function in any controller. However, you can set several properties programatically.

The `modal` controller is injected into all your application's controllers and set as the `modal` property. Thus, calling `this.get('modal')` from any controller returns the singleton modal controller.

On `modal` property, you can set the following properties:

- `controller` (see warning)
- `defaultOutlet`
- `defaultParentView`
- `model` (see warning)
- `template` (see warning)
- `transitionDuration`
- `defaultView`
- `view`

**Warning**: All properties will be applied to the next modal rendered when you use `show()`. Modals that are already rendered when you change one of the above properties will not be affected. Thus, you can actually render two completely different looking modals in different outlets and show them at the same time. However, this also means that the property values persist from modal to modal. ** The `showModal()` method clears the previously set values and, therefore, it is the recommended way to show all modals, as covered in [[usage|Usage]].**


### defaultOutlet

`defaultOutlet` is the name of the outlet you will render the modal into. To change the default value, extend the modal controller in your app:

```js
// app/controllers/modal.js

import ModalController from 'ember-modals/controllers/modal';

export default ModalController.extend({
  defaultOutlet: 'anotherName' // New default
});
```

If the outlet is not in your `application.hbs` template you will also have to set `defaultParentView` (see below).

Property | Value
---------|--------
name     | defaultOutlet
type     | String
default  | 'modal'


### defaultParentView

`defaultParentView` is the name of the view whose template you will find the outlet named by `defaultOutlet` in.

**Warning**: If the view's template is named different from the view this property will not take effect.

```js
// app/controllers/modal.js

import ModalController from 'ember-modals/controllers/modal';

export default ModalController.extend({
  defaultParentView: 'index' // New default
});
```

Property | Value
---------|--------
name     | defaultParentView
type     | String
default  | 'application'


### transitionDuration

`transitionDuration` is the fallback duration of the modal's hide/show animation. If you set a css transition on the modal element (identified using the `role="dialog"` attribute), that transition duration will automatically be identified in the `modal` view, overriding this value. Hence, it is a fallback unless you use JS for your modal animations.

```js
// app/controllers/modal.js

import ModalController from 'ember-modals/controllers/modal';

export default ModalController.extend({
  transitionDuration: 750
});
```

Property | Value
---------|--------
name     | transitionDuration
type     | String
default  | 'modal'

### defaultView

`defaultView` is the name of the view used to render your template inside. This defaults to the application's `modal` view. You can change `defaultView` default as follows:

```js
// app/controllers/modal.js

import ModalController from 'ember-modals/controllers/modal';

export default ModalController.extend({
  defaultView: 'another-view' // New default
});
```

In most cases, however, you will probably want to change the `modal` view's functionality rather than override the `defaultView`. Please read on to [customizing the view](#customizing-the-view)

Property | Value
---------|--------
name     | defaultView
type     | String
default  | 'modal'

------


## Customizing the View

In most cases you will probably want to change the `modal` view's functionality rather than override the `defaultView` option. To do this, extend `ember-modals/views/modal` in your app's modal view:

```js
// app/views/modal.js

import ModalView from 'ember-modals/views/modal';

export default ModalView.extend({
  overlayClassName: 'fullscreen' // Overrides the modal view's default value of 'overlay'
});
```

This addon will automatically use your newly defined `modal` view.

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

If you want to use multiple views for different modals, it is reccomended you extend this addon's modal view in a view with a different name and pass that name using the `showModal()` method:

```js
// app/views/other-modal-view.js

import ModalView from 'ember-modals/views/modal';

export default ModalView.extend({
  // Functionality different to a regular modal here
});
```

Then, pass the view name with your template name using `showModal()`. For example:

```js
// app/controllers/some-route.js

import Em from 'ember';

export default Em.ObjectController.extend({

  setupModal: function() {;
    this.showModal({
      template: 'some-template',
      view: 'other-modal-view'
    });
  }

});
```

You next modal will still use the `defaultView` view for the modal. If you know you're going to use a certain view for a while you might prefer to set `defaultView` programatically and then change it back at a later point in time.

**Warning**: If the view specified by `defaultView` does not extend `modal-view` you are responsible for handling showing and closing functionality - you should use this addon's `addon/views/modal.js` for reference. However, **it is highly reccomended that every view you use for `defaultView` extends `ember-modals/views/modal`.**

------


## Animations

Depending on your required browser support, you may use CSS transitions/animations, JavaScript animations, or a combination of both (e.g. a fallback for IE8 and IE9).

If you're just using CSS animations then you shouldn't have to customize your modals. Just note that, if your main transition or animation runs an element other than `.modal` you will need to change `setTransitionDuration()` method in the `modal` view to identify the correct CSS transition duration to sync your CSS and JS transition durations.

Multiple hooks are available for you to animation the overlay and modal. See [[styling|Styling]] for more information.

Personally, I'd advocate for using [Velocity](http://julian.com/research/velocity/) for all animations because of the points [discussed in this post](http://davidwalsh.name/css-js-animation). If you're like me and want to use JS animations, read on...


### JS animations

To add JS animations to your modal (whether as a fallback or not), you should extend the `modal` **view's** `show()` and `hide()` methods whilst calling `this._super()`. For example:

```js
// app/views/modal.js

import ModalView from 'ember-addons/views/modal';

export default ModalView.extend({

  hide: function() {
    this._super();

    // Slightly faster exit animation
    this.$().velocity('slideUp', this.get('transitionDuration') / 1.5);
  },

  show: function() {
    this._super();
    this.$().velocity('slideDown', this.get('transitionDuration'));
  },

});
```

**Warning**: If you do not call `_super()` you will get unexpected behaviour and it will make upgrading your version of `ember-modals` a little harder. **Always call `this._super()` when extending `show()` and `hide()`.**

------

You might prefer to detect CSS transitions using Modernizr and supply a JS fallback animation using Velocity for older browsers. In this case you would do something like:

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
