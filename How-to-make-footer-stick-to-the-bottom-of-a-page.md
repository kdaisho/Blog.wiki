Aligning the footer at the bottom of a web page can be surprisingly challenging, even in 2023. However, with this technique, you should be able to achieve a reliable and effective solution.

```html
<div class="layout">
  <nav>...</nav>
  <main>...</main>
  <footer>...</footer>
</div>
```

```css
.layout {
  display: flex;
  flex-flow: column nowrap;
  min-height: 100vh;
}

footer {
  margin-top: auto;
}
```

You might think that it also works with `justify-content: space-between` on `.layout`, and `margin-top: auto` is not necessary, but if you do this, and if the main content is not large enough to fill, the main content will be forced to position in the middle of the page (vertically centered).

If you want the main content to follow a normal HTML elements flow (from top to bottom), you can't set `justify-content: space-between`. Insread, you need to set it to `flex-start` or use the default value which is `flex-start` by not defining it at all.

The key here is to give the footer `margin-top: auto`.

At first glance, it may seem that using `justify-content: space-between` on the `.layout` element eliminates the need for `margin-top: auto`. However, if you use this combination and the main content doesn't fill the entire container, it will be vertically centered, which may not be what you want. To maintain the normal top-to-bottom flow of HTML elements, you should use `justify-content: flex-start` or leave it undefined. To ensure that the footer stays at the bottom of the container, set its `margin-top` to `auto`.
