Niepce is a ready to use starter kit but ultimately, once you made it yours, you should be able to modify it to fit your own needs.  
To do so you will need to understand the structure of the project and know how everything works.

This is the project structure and what really matters (everything else is not that relevant but you shouldn't blindly remove stuff nonetheless).
```
_config/
├─ filters.js
_data/
├─ niepce.js
_includes/
content/
├─ pages/
├─ posts/
├─ blogposts/
public/
├─ css/
├─ img/
│  ├─ sprite/
├─ js/
eleventy.config.js

```

- The `eleventy.config.js` file is where we setup eleventy, add plugins or custom collections, handle assets, etc. This is also where usually we add custom filters but for readability's sake those were moved in the `_config/filters.js`
- The `_data` folder is where are stored custom data that can be used within eleventy. This is where the Niepce config file is stored.
- The `includes` folder is where are stored all templates to build pages. Those don't generate pages directly but are use to do so.
- The `content` folder is where the pages actually are made. Each of the subfolder is for a particular type of page.  
  - `posts` is for all the pictures you want to publish  
  - `pages` is for all the unique pages such as archives, categories, series, the about page, the contact form, etc.
  - `blogposts` is for blogging, same logic as the picture posts but for words
- The `public` folder is where all the assets needed to build the portfolio are stored.
  - `css` is for design themes. By default there's just the `niepce.css` theme but there could be more in the future or you could store your own theme there as well.
  - `img` is where to store images, like your logo or your banner for OpenGraph. The `sprite` subfolder is used to store SVG files that will be mounted in the website as a sprite of multiple SVG, typically used for icons.
  - `js` if for JavaScript files