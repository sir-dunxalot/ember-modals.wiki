Previous: [[Usage]] | Next: [[Styling]]

------

This addon is built to be highly customizable. It's main function is providing a simple API for you to manage modals in your JavaScript whilst getting out of the way for styling and templating, allowing you to match your styleguide and mockups precisely.

- [Modal controller properties](#modal-controller-properties)
- [Changing core functionality](#changing-core-functionality)

## Modal Controller Properties

As was mentioned in [[usage|Usage]], the easiest way to render modals is using the `showModal()` helper function in any controller. However, you can set several properties programatically.

The `modal` controller is injected into all your application's controllers and set as the `modal` property. Thus, `this.get('modal')` returns the singleton modal controller.

On this controller, you can customize the following properties:

- `controllerName` (see warning)
- `model` (see warning)
- `outlet`
- `templateName` (see warning)
- `transitionDuration`
- `viewName`

**Warning**: All properties will be applied to the next modal rendered using `show()`. Modals that are already rendered when you change one of the above properties will not be affected. Thus, you can actually render two completely different looking modals in different outlets and show them at the same time. However, this also means that the property values persist from modal to modal. `showModal()` clears the previously set value and, therefore, it is the recommended way to change `controllerName`, `model`, and `templateName`, as covered in [[usage|Usage]].


### outlet

The name of the outlet you will render the modal into. To change this, extend the modal controller in your app tree's:

```
// app/controllers/modal.js

import ModalController from 'ember-modals/controllers/modal';

export default ModalController.extend({
  outlet: 'anotherName'
});
```

Property | Value
---------|--------
name     | outlet
type     | String
default  | 'modal'


### transitionDuration

The fallback duration of the modal's hide/show animation. If you set a css transition on the `.modal` element, that transition duration will be identified in the `modal` view and will override this value. Hence, it is a fallback unless you use JS for your modal animations.

```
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

The name of the view to use to render your modal. This defaults to the application's `modal` view. Should you wish to change this view's functionality simply extend this addon's modal view. For example:

```
// app/views/modal.js
import ModalView from 'ember-modals/views/modal';

export default ModalView.extend({
  overlayClassName: 'fullscreen' // Overrides default value of 'overlay'
});
```

If you just want to change the layout that wraps the modal you don't have to extend the `modal` view. Simply specify a different template at the correct path:

```
// app/templates/modal.hbs
<div class="modal_wrapper-alt">
  <section class="modal">
    {{yield}}
  </section>
</div>
```

You can reference the addon's original template files (located at `app/templates/`) for more info.

Alternatively, if you want to use muliple view for different modals, it is reccomended you extend this addon's modal view in a view with a different name:

```
// app/views/other-modal.js
import ModalView from 'ember-modals/views/modal';

export default ModalView.extend({
  // Functionality different to a regular modal here
});
```

Property | Value
---------|--------
name     | viewName
type     | String
default  | 'modal'

------

Previous: [[Usage]] | Next: [[Styling]]
