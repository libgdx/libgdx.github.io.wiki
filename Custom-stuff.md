## What does the theme offer?
The minimal mistakes theme, that is used here, supports some nice features ([galleries](https://mmistakes.github.io/minimal-mistakes/docs/helpers/#gallery), [header images](https://mmistakes.github.io/minimal-mistakes/docs/layouts/#header-overlay), [tables of content](https://mmistakes.github.io/minimal-mistakes/docs/layouts/#table-of-contents)), which are detailed in their [documentation](https://mmistakes.github.io/minimal-mistakes/docs/quick-sb). Please note that most of the stuff that minimal mistakes provides has to be done in the frontmatter.

## Custom additions
There are also some custom additions (like widgets), which can be used.

### Elements
These are located in the [_includes](https://github.com/libgdx/libgdx.github.io/tree/master/_includes) directory).

- Breadcrumbs (`{% include breadcrumbs.html %}`)
- Carousel: 
```html
<div style="max-width: 545px; margin-left: auto; margin-right: auto;">
      {% include carousel.html elements=page.carousel_elements height="103.8" unit="%" duration="7" %}
</div>
```
- Status badges (used in the roadmap; `{% include status.html is='planned' %}`)
- A list element (used on the features page; `{% include list.html title="Audio" items=page.list1 %}`, where `list1` is defined in the frontmatter)
- A preview of the latest post with a certain tag (used on index; `{% include tag_preview.html tag="changelog" type="left" %}`; also configured via the frontmatter)

### Notable changes to existing classes, etc.
- An author note on top of posts (_includes/page__metadata.html)
- Custom `wide2` stye to disable the left sidebar (in _sass/minimal-mistakes.scss)
- Custom Footer Links (_includes/footer.html)
- Favicons (_includes/head/custom.html)
