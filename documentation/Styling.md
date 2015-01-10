Previous: [[Customization]]

------

As previously mentioned, this addons's main function is providing a simple API for you to manage modals in your JavaScript whilst getting out of the way for styling and templating. However, stylesheets for layout, basic styling, and animations are included and maybe be imported into your application to allow you to use the modals in a user-facing app immediately.

To import the stylesheets, set the following values in your app's Brocfile's `modals` option:

```js
var app = new EmberApp({
  modals: {
    layout: true,
    style: true,
    animation: 'super-scale'
  }
});
```

### layout

If `true`, will import styling to positioning the modal in the window.

### style

If `true`, will import basic styling for your modal adding the following:
- A transparent-black overlay
- A clean white modal with size containment
- A close icon

### animation

When set, adds a CSS transition to the hiding and showing of your modals. Please note, these stylesheets do not support IE9 and below - you should set a fallback animation as discussed in [[customization|Customization#animations]].

`animation` accepts the following values:
- `fade`
- `scale`
- `slide-up`
- `slide-down`
- `flip`
- `super-scale`

All animations are based on the [great work of Codrops](https://github.com/codrops/ModalWindowEffects) and [demos are available here](http://tympanus.net/Development/ModalWindowEffects/).


## Customizing the Styling

You can use any combination of this addon's stylesheets and your own. All imported stylesheets will be prepended to your app's stylesheets so overriding CSS rules should be easy.

------

Previous: [[Customization]]
