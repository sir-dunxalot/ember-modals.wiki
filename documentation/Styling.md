Previous: [[Customization]]

------

As previously mentioned, this addon's main function is providing a simple API for you to manage modals in your JavaScript whilst getting out of the way for styling and templating.

**However**, stylesheets for layout, basic styling, and animations are included and may be imported into your application, allowing you to use modals in a user-facing app immediately.

To import the stylesheets, set the following values in your app's Brocfile's `modals` option:

```js
var app = new EmberApp({
  modals: {
    layout: true,
    style: true,
    animation: 'scale'
  }
});
```


### Layout

If `layout: true`, this will import styling to position the modal in the window.


### Style

If `style: true`, this will import basic styling for your modal by adding styling for the following:
- A transparent-black overlay
- A clean white modal with size containment
- A close icon


### Animation

When an accepted value is set for `animation` this adds CSS transitions to hide and show modals. Please note, these stylesheets do not support IE9 and below - you should set a fallback animation as discussed in [[customization|Customization#animations]].

`animation` accepts the following values:
- `fade`
- `scale`
- `slide-up`
- `slide-down`
- `flip`
- `super-scale`

All animations are based on the [great work of Codrops](https://github.com/codrops/ModalWindowEffects) and [demos are available here](http://tympanus.net/Development/ModalWindowEffects/).


## Customizing Your own Styling

You can use any combination of this addon's stylesheets and your own. All of these addon's imported stylesheets will be prepended to your app's stylesheets so overriding CSS rules in your own stylesheets should be easy.

In your own stylesheets, you have a couple of options for animations elements.

### Advised Method

The modal overlay element, which wraps all modal tempates, has an `aria-hidden` attribute. When the modal is shown, this value will change from `aria-hidden="true"` to `aria-hidden="false"`.

Thus, add your 'showing' animation to the following hook:

```css
.overlay[aria-hidden="true"],
.overlay[aria-hidden="true"] .modal {
  opacity: 1;
}
```

The hidden style can be added to `[aria-hidden]` or `[aria-hidden="true"]`:

```css
.overlay[aria-hidden]
.overlay[aria-hidden] .modal {
  opacity: 0;
  transition: opacity 0.5s;
}
```

Any styles that should apply to both situations can be applied to `.overlay`/`.overlay .modal` *or* `.overlay[aria-hidden]` depending on css specificity and the use case.


### Alternative Method

A `.visible` class is appended to the overlay when it's shown. Thus, you can write your stylesheet as follows:

```css
.overlay
.overlay .modal {
  opacity: 0;
  transition: opacity 0.5s;
}

.overlay.visible,
.overlay.visible .modal {
  opacity: 1;
}
```

Of course, you can extend or overwrite the modal view's core functionality to work however you like. See [[customization|Customization]] for more info.

------

Previous: [[Customization]]
