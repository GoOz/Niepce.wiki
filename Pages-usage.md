****Niepce**** comes with pre-made pages, mostly as examples, located in the folder `content/pages/`.

You can modify them, remove them or keep them as they are.  

## Ignoring pages
If you wish to **not** use a page there's 2 ways of doing it, the first is properly done, the second works but not as good:
- Add the page in the `ignored_pages` option in `_data/niepce.js`. The `key` should be the name of the file (without the extension).
- In the frontmatter of the page's file, set permalink to `false`, also if there's an `eleventyNavigation` set you should remove it or the page link will still appear in the sidebar's navigation.

> [!WARNING]
> In both cases, if you're running a local web server with a `npm run start` it won't be applied until you stop and launch again the web server.

The first method will tell _eleventy_ to just ignore those files, meaning it won't even make it to the pipe, giving a performance bonus on the build time.  
The second method though will not. It will still work in the end but the files will be interpreted by _eleventy_ and just not built at the end.  
That's why the first method is preferred.

## Removing pages

If you really don't want a page you can still remove the file entirely but, in any future update if you get the updated kit, those files might resurface. It's surely quick and effective but not really future proof. 

Keep that in mind.

## Create or modify generic pages

For a page to exist, it needs some metadata, called in _eleventy_'s case [**frontmatter**](https://www.11ty.dev/docs/data-frontmatter/). It must be at the top of the file and look like this (using YAML syntax):

```md
---
layout: layouts/page.njk
eleventyNavigation:
  key: My page
  order: 1
title: My title
permalink: /my-new-page/
--- 
```

| key | required | description |
| --- | -------- | ----------- |
| `layout` | yes | Layout of your choice from the `_includes` folder |
| `title` | yes | Title of the page, also appears on the tab's name |
| `permalink` | yes | URL slug of the page, relative from the website base URL |
| `eleventyNavigation.key` | no | Label for a link in the navigation (automatically added) pointing to this page |
| `eleventyNavigation.parent` | no | Label of the parent link in the navigation if you want a second level navigation |
| `eleventyNavigation.order` | no | Position of the link to this page in the navigation (default `0` which means it would get in first position) |
| `grid` | no | Define the type of grid you want to use for this page. Only working if the page uses one of those layouts : `archives.njk`, `category.njk`, `series.njk`, `index.njk` |

There is other available frontmatter keys, builtin in _eleventy_, if you have specific needs. Check the [11ty documentation](https://www.11ty.dev/docs/).

> [!NOTE] 
> Everything after the _frontmatter_ will be considered as _content_ and will be injected as formatted text in the page.

## Categories and series

A category is like a tag (it actually relies on the tag functionality in _eleventy_), it groups pictures of the same kind. Let's say you take a picture of moutains in the Alps and tag it with the `landscape` tag and you do the same with a picture of the sea from a beach. Both are landscapes, but both are also in totally different context.

A series is quite the opposite. It groups pictures of the same ambiance, location, people, theme, etc… you decide. Let's say you go on a trip to Scotland and you want all those pictures you took there together, even if you have in this groups landscapes, portraits, street photographies, etc, you'll use a series.

### How to create a new category 

Create a new markdown file named like `category_foobar.md` in the `content/pages/` folder.

> [!CAUTION]
> The prefix `category_` on the filename is mandatory.

Then open the file and fill it with metadata in the _frontmatter_ like this:

```md
---
layout: layouts/category.njk
eleventyNavigation:
  key: Foobar 
  parent: Categories
title: Posts tagged “Foobar”
permalink: /category/foobar/
category: Foobar
grid: instagrid
cover: pic-1
---

_My Foobar pictures._
```

- For `layout`, you must choose the `layouts/category.njk` layout
- For `eleventyNavigation.key`, this would be the label for the navigation
- For `title`, just write whatever you see fit
- For `permalink`, it can be whatever path you want really, just make sure it is slugify (all lowercase, no special characters except `-` instead of spaces
- For `category`, that's the proper name of the category
- For `grid`, set the grid of choice for this category, omit this if you're ok with the default one set in `niepce.grid`
- For `cover`, set the category's cover picture, used on pages which list categories. If you don't set it the last picture added with this category will be used instead. The value expected is the post's `fileSlug`, which is the relative URL without the `/`. _(e.g: if the permalink is `/my-cute-dog/` then the `fileSlug` will be `my-cute-dog`)_

### How to create a new series

It's pretty much the same logic as a category, create a new file `series_foo.md` in `content/pages/` and add the frontmatter:

> [!CAUTION]
> Just like a category, the prefix `series_` on the filename is mandatory.

```md
---
layout: layouts/series.njk
eleventyNavigation:
  key: Colorful
  parent: Series
title: Colorful series
permalink: /series/colorful/
seriesName: Colorful
grid: justified
cover: my-cute-dog
---

**Colors everywhere**
```

The differences are:
- For `layout`, you'll want to use the `layouts/series.njk` layout
- For `seriesName`, (instead of `category`) you'll set the proper name of the series.

Once you created your categories and series like this they will appear on the `categories.md` and `series.md` pages.

## Contact page

### Setting the contact form

Making a contact form in a static website is kinda… not possible… or it means you're not really doing a static website in the end.  
You'll definitely need a backend solution to get the sender's information and its message and mail it using the SMTP protocol **BUT** you can do that yourself on the side (if you have the skills) or use a third party service to do that for you.

That's the way it's meant to work in **Niepce**.

There's multiple third party services for such contact form out there. Some needs to load a script, some need a hidden input, some others just need an action URL.  
I built the contact form to deal directly with the latter, but with a few tweaks you can use any other kind of services.

The only service I found that just works without even an account is [Postcatch.io](https://postcatch.io/). Of course it has its limitation for a free service (but paid options as well if you need), you could also take a look at [Formspree.io](https://formspree.io/guides/eleventy/) or [FormBackend](https://www.formbackend.com/11ty-form).

Anyway, once you chose you service and got a URL with an token/identifier, you can add that URL as the value of `form_link` in `_data/niepce.js` 

### Setting the contact success page

By default, **Niepce** comes with the pre-made success page `content/pages/contact_sent.md` which you can modify as you wish but note that if you change its `permalink` you must update the value of `form_sent_page` in `_data/niepce.js`.

## Exceptions

In the `content/pages/` folder there is a few particular files.

### `sitemap.xml.njk`

This file generate the `sitemap.xml` file which is very useful for Search Engines. I strongly suggest you keep it as is.

### `feeds_posts.njk` and `feeds_blogposts.njk`

Those 2 files generates your pictures feeds and your blog posts feed. Whether you believe in feeds or not, there is still people who do, I suggest to keep them, even if you're not using the blog posts, it will just be empty for ever.

### `include_footer.md`

Any file with a filename started wit `include_*` is ignored by _eleventy_'s build task and are only directly injected in pages.  
`include_footer.md` for example is injected at the bottom of the sidebar. If you don't need such content just empty the markdown file and keep it for reference.

### `link_digital_garden.md`

This file is a reference on how to do external links in your navigation. I suggest to prefix those kind of file with `link_*` but you do you.
