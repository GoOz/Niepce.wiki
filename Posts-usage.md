**Niepce** comes with pre-made posts located in the folder `content/posts/`.  
Those are only examples for you to look at and you want to remove them all in the end.

> [!CAUTION]
> You can remove everything in this folder **BUT DO NOT** remove the `posts.11tydata.js` file. It has to stay otherwise you'll have building issues.

## How to create a new post

What I like to do, even if it's not mandatory, is to create a folder per post to keep everything tidy and predictable. You can do it your way but for this example I'm going to assume your doing mine.

So create a new folder in the `content/posts/` folder like `my-new-post`, then create a markdown file `/my-new-post/index.md` and add your picture in the same folder `/my-new-post/photo.jpg`.

Now open the `index.md` markdown file of this folder and let's feed it with some _frontmatter_ like this:

```md
---
title: Title of the post
date: 2026-04-20
photo: photo.jpg
photo_alt: Portrait
tags: Portrait
series: Mary
featured: true
tw: food
print_max: 30
print_current: 12
print_show_max: true
print_link: "../shop/"
permalink: /my-picture/
---
```

Now let's review those parameters:

| key | required | description |
| --- | -------- | ----------- |
| `title` | yes | Title of your post but most importantly it used to generate the URL of the post if there's no `permalink` set |
| `date` | yes | Publishing date of your post (date in ISO date format: `YEAR-MONTH-DAY`) |
| `photo` | yes | Path to you picture, relative to this markdown file |
| `photo_alt` | yes | Alternative text of your picture, in case it doesn't load or for screen reader clients |
| `tags` | no | Tags must match exactly the associated category (case-sensitive). If you only have one you can just write it `tags: portrait` but if you have more then you'll need to write an array like so `tags: [portrait, mary]` |
| `series` | no | Series to be associated with |
| `featured` | no | Pin your picture as featured, it will appear in the splash screen's slideshow if you enabled it. If not, it will do nothing. |
| `tw` | no | Flag your picture with a trigger warning (NSFW, nudity, food…). The picture will be blurred on every list views and the reason will be displayed. Though, it's important to notice that the picture on the dedicated page will not be blurred and the reason will not be displayed. Same thing with the images in the RSS feed. |
| `print_max` | no | Maximum number of limited edition prints you would sell of that picture. Depending on the country you live in it can vary. For example, it's 30 in France. |
| `print_current` | no | Current number of prints sold. You'll need to update this number everytime you sell a print. |
| `print_show_max` | no | Displays the maximum number of prints you can make (default to `false`) |
| `print_link` | no | URL to the page where the user can buy the print or to a page on your website explaining how to buy one. An exemple page (shop.md) exists to help you, remove it if you don't need it.  |
| `permalink` | no | Relative URL of the post. By default the title is used to generate the URL but you can override this behaviour by setting this option |