Our blog uses the [Minimal Mistakes](https://mmistakes.github.io/minimal-mistakes/) theme by Michael Rose, which offers quite a few cool features, including, amongst other: [feature rows](https://mmistakes.github.io/minimal-mistakes/docs/helpers/#feature-row), [galleries](https://mmistakes.github.io/minimal-mistakes/docs/helpers/#gallery), [header images](https://mmistakes.github.io/minimal-mistakes/docs/layouts/#header-overlay), [tables of content](https://mmistakes.github.io/minimal-mistakes/docs/layouts/#table-of-contents)) and much more. Just check out Minimal Mistake's [extensive documentation](https://mmistakes.github.io/minimal-mistakes/docs/quick-sb)! Please note that most of the stuff that Minimal Mistakes provides has to be configured in the front matter.

Some examples of what Miminal Mistakes offers:

## Alignment
```markdown
![](/assets/images/posts/2021-03-15/header.png){: .align-center}
```

- This centres the image horizontally. 
- Further information can be found [here](https://mmistakes.github.io/minimal-mistakes/docs/utility-classes/#text-alignment).

## Galleries
- Minimal Mistakes also offers image grids, called galleries, see [here](https://mmistakes.github.io/minimal-mistakes/post%20formats/post-gallery/). 
- They shouldn't be confused with our [[carousels|Custom Additions#Carousel]]. 

## Notice blocks
```
The latest version of dependencies can, as always, be found here. {: .notice--info}
```

- Notice tags highlight certain blocks of text. 
- See [here](https://mmistakes.github.io/minimal-mistakes/post%20formats/post-notice/) further information. 
- The style used on libgdx.com is adapted in _sass/minimal-mistakes.scss.

## Videos
```markdown
{% include video id="3kPK_O6Q4wA" provider="youtube" %}
```

- The above liquid tag includes a video preview on the post/page. 
- A certain playlist can be provided as follows:

```
{% include video id="aDPNMxUKLRw?list=PLqpawGIg6Qj5CvjOaCbB536z862XhjPQi" provider="youtube" %}
```


