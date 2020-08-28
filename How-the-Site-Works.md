The main types of content for Jekyll sites are pages and posts. A **[[page|pages]]** is for standalone content that isn't associated with a specific date, such as our "Features" page. The repo contains a directory named _pages that contains all pages. A **[[post|posts]]** is a blog post. They are saved within the _posts directory.

# General
All **pages** and **posts**  need to have a YAML frontmatter, for example this one:

```
---
permalink: /best_url_path_4_ever/
title: "Super Nice Page Title"
---
```

After this frontmatter, everything can be written in **markdown**.