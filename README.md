**To Do**
* N/A

Note to self: Github automatically creates the path for public repos in github pages in Settings -> Pages

## Shared footer

`footer.js` is the footer for the homepage and every project page. Change it here and it changes everywhere, usually within about 10 minutes.

To use it on a project page, leave about 72px of bottom padding on the `body` and add:

```html
<site-footer back></site-footer>
<script src="https://franklinliu.com/footer.js" defer></script>
```

`back` adds the arrow to the homepage. Leave it out on the homepage itself.

## Shared font and colors

`theme.css` holds the font and colors every page shares, as CSS variables. Load it before the page's own CSS, then use variables such as `var(--ink)` and `var(--bg)`:

```html
<link rel="stylesheet" href="https://franklinliu.com/theme.css">
```
