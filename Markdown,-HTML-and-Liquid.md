The pages of our site are primarily formatted via markdown and HTML.

## Markdown
Markdown is a lightweight and easy-to-use syntax for styling texts. Mostly, Markdown is just regular text with a few non-alphabetic characters thrown in, like `#` or `*`. GitHub offers a very [concise guide](https://guides.github.com/features/mastering-markdown/) for Markdown.

A more complete guide, which is also specifically oriented towards Kramdown (the Markdown processor our website uses), can be found [here](https://kramdown.gettalong.org/quickref.html).

#### Example:
```markdown
### Other notable changes:
- Updated to **MobiVM 2.3.11** (which supports the latest Apple devices, but not yet the [iOS 14 bindings](https://dkimitsa.github.io/2020/10/23/robovm-2-3-11-released/))
- The audio backend on GWT was changed to the WebAudio API. When updating existing projects, you can remove the soundmanager JS files from your _webapp_ folder and the references to it from _index.html_.
- The GWT backend now supports resizable applications via the use of `GwtApplicationConfiguration`. The old resizing code from your HTMLLaunchers can be removed.
```

## HTML
Behind the scenes Markdown is converted to HTML code. This allows us to use HTML in-between all the markdown. This is especially useful for flexible styling and more elaborate widgets (in particular, when involving Javascript).

#### Example:
```html
<div class="notice--primary">
  <p>
    Hey everybody! As announced in <a href="/news/2021/01/devlog_5_community_showcases">Status Report #5</a> we want to give creators of interesting community projects the opportunity to present their exciting libraries or tools on the official blog. This is the second of these <b>Community Showcases</b>, in which Gempukku Studio is going to present his <a href="https://github.com/marcinsc/libgdx-graph">libGDX-graph tool</a>!
  </p>
  <p>
    If you are interested in other cool community projects, be sure to check out the <a href="https://github.com/rafaskb/awesome-libgdx#readme">libGDX Awesome List</a> as well. To participate in future showcases, take a look <a href="https://github.com/libgdx/libgdx.github.io/wiki/Community-Showcases">here</a>.
  </p>
</div>
```

## Liquid
Liquid is Jekyll's templating language. It has support for variables (usually dealt with in two curly braces, e.g. `{{ variable }}`) and performing logic statements (e.g. `{% if statement %}`). Find out more in the [Liquid documentation](https://jekyllrb.com/docs/liquid/).

#### Example:
```markdown
# Features
## Rendering pipeline definition
You can define the entire rendering pipeline workflow in your application, using nodes in a graph.

![](/assets/images/posts/2021-02-06/pipeline.png){: .align-center}

[...]

## Post-processors (blur, bloom, depth of field, etc)
LibGDX-graph contains a few built in post-processing effects that can be used out of the box in your projects. Those are
the most common and most useful ones - Gaussian Blur, Bloom, Depth of Field and Gamma Correction. For further
information, on those nodes - please refer to this video:

{% include video id="wRWVgO0aAlk?list=PLqpawGIg6Qj5CvjOaCbB536z862XhjPQi" provider="youtube" %}

```
