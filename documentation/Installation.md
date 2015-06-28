Next: [[Usage]]

------

via NPM:

```shell
ember install:addon ember-modals
```

And then add the modal outlet to your application template:

```hbs
{{!--app/templates/application.hbs--}}

{{outlet}}
{{outlet 'modal' name='modal'}}
```

It's advised that your put the `modal` outlet after your application's `{{outlet}}` to avoid using z-index in unnecessary places in your CSS.

Please note, you can customize modal outlet names by [[extending the modal controller|Customization]]. You can even use multiple outlets.

Then, add the application route mixin to your app:

```js
// app/routes/application.js

import Ember from 'ember';
import ApplicationRouteMixin from 'ember-modals/mixins/routes/application';

export default Ember.Route.extend(
  ApplicationRouteMixin, {

});
```

------

Next: [[Usage]]
