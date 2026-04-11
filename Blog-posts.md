In addition to picture posts you can now write some words, just like any blog post.  
As it is a side feature though, it is simplified to its core, there's no comment or like system, nor tags.
It just needs a date, a title and some content.

### How to create a blog post

To add a new blog post, create a markdown file in the `blogposts` folder.

As _frontmatter_ it only needs:

```md
---
title: My title
date: 2026-04-05
permalink: /my-thoughts/
---
```

| key | required | description |
| --- | -------- | ----------- |
| `title` | yes | Title of your blog post but most importantly it used to generate the URL of the post if there's no `permalink` set |
| `date` | yes | Publishing date of your post (date in ISO date format: `YEAR-MONTH-DAY`) |
| `permalink` | no | Relative URL of the post. By default the title is used to generate the URL but you can override this behaviour by setting this option |

And that's it.
