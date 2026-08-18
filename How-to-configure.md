To make it easier for you to configure you Niepce's instance, there is a config file for you to edit.

This config file is `_data/niepce.js` and it goes like this:

```js
export default {
  // WEBSITE INFORMATIONS
  title: "Niepce",
  url: "https://portfolio.niepce.tld",
  language: "en",
  locale: "en_US",
  description: "Niepce's personal portfolio",
  author: {
    name: "Nicéphore Niépce",
    email: "nicephore@niepce.tld",
    url: "https://www.niepce.tld",
  },

  // SPLASH SCREEN
  splash: {
    enabled: true,
    link: "Browse",
    line: "Take a look at my work…",
  },

  // THEME
  theme: "niepce",
  theme_variant: "auto", // "light" | "dark" | "auto"
  grid: "justified", // "justified" | "instagrid" | "masonry" | "monocolumn"

  // THEME OPTIONS
  ignored_pages: {
    archives: false,
    contact: false,
    blogposts: false,
  },
  home: {
    last_items: {
      enabled: true,
      nb_items: 8,
    },
    categories: true,
    series: true,
    blogposts: {
      enabled: true,
      nb_items: 3
    }
  },
  animations: true,
  logo: "",
  exif: true,
  shop_link: "Buy a print",
  form_url: "",
  form_sent_page: "/thank-you/",

  // SOCIAL NETWORKS
  social_banner: "",
  socials: {
    "500px": "",
    behance: "",
    deviantart: "",
    flickr: "",
    glass: "https://glass.photo/gooz",
    instagram: "https://www.instagram.com/gooz/",
    notos: "",
    pixelfed: "https://pixelfed.social/i/web/profile/422334934806983747",
    tumblr: "",
  },
}

```

Now let's break it down and review all those options.

## Website informations

| Key  | Value | Description |
| ------------- | ------------- | ------------- |
| `title`  | `String`  | Title of your website used on every page and for the RSS feeds | 
| `url`  | `String`  | Final URL of your website, mostly used to generate absolute URLs for the RSS feeds and Open Graph assets |
| `language` | `String` (language subtag matching [BCP 47 language specification](https://developer.mozilla.org/en-US/docs/Glossary/BCP_47_language_tag)) | Used everywhere to tell clients which language is mostly used on your website |
| `locale` | `String` (region subtag matching [BCP 47 language specification](https://developer.mozilla.org/en-US/docs/Glossary/BCP_47_language_tag)) | Used for OpenGraph and SEO to tell the localization used on your website |
| `description`  | `String`  | Used for OpenGraph and SEO | 
| `author.name`  | `String`  | Used for RSS feeds informations | 
| `author.email`  | `String` (email pattern) | Used for RSS feeds informations | 
| `author.url`  | `String` (URL pattern) | Used for RSS feeds informations | 

## Splash screen

| Key  | Value | Description |
| ------------- | ------------- | ------------- |
| `splash.enabled`  | `Boolean`  | Set to `true` to enable the splash screen before the homepage or `false` if you don't want to use it. Pictures displayed in the slideshow will be the ones with the `featured: true` metadata | 
| `splash.link`  | `String`  | Label of the link that will close the splash screen and lead the visitor to the homepage | 
| `splash.line`  | `String` (optional)  | A welcoming sentence displayed just before the link. Set an empty string `""` if you don't want such a sentence  | 

## Theme

| Key  | Value | Description |
| ------------- | ------------- | ------------- |
| `theme`  | `String` (default `niepce`) | Name of the theme to use. To this day there's just one theme called `niepce` but if you want to make your own, create a CSS file in the `public/css/` folder and set the name of the file here |
| `variant`  | `light`, `dark` or `auto` | Choosing a specific theme will enforce it for everyone but choosing `auto` will display one or the other depending on the user's OS preferences. |
| `grid`  | `masonry`, `justified`, `instagrid` or `monocolumn` | Choose a default grid rendering. This is just the default setting, you will be able to overwrite this default for each page |

## Theme options

| Key  | Value | Description |
| ------------- | ------------- | ------------- |
| `ignored_pages.archives`  | `Boolean` | _Archives_ is a page listing all your pictures posts whatever the context (category or series wise). If you don't wan't such a page on your portfolio set this setting to `true` |
| `ignored_pages.contact`  | `Boolean` | _Contact_ is a page with a contact form. It will require a third party service to use it. If you don't wan't such a page on your portfolio set this setting to `true` |
| `ignored_pages.blogposts`  | `Boolean` | _Blogposts_ is a feature that lets you write words as blog posts aside from the pictures . If you don't wan't to use such a feature on your portfolio set this setting to `true` |
| `home.last_items.enabled`  | `Boolean` | If `true` it displays a block of n last pictures posts on the home page |
| `home.last_items.nb_items`  | `Number` | Number of pictures posts to display on the home page  |
| `home.categories`  | `Boolean` | If `true` it displays a block of all categories on the home page |
| `home.series`  | `Boolean` | If `true` it displays a block of all series on the home page |
| `home.blogposts.enabled`  | `Boolean` | If `true` it displays a block of n last blog posts on the home page |
| `home.blogposts.nb_items`  | `Number` | Number of blog posts to display on the home page |
| `animations`  | `Boolean` | Displays small and smooth animations on images when pages load |
| `logo`  | `String` | It can be a path to your logo (any image format that can be displayed in a HTML `img` tag) which can be anywhere in the `public` folder or even remote **OR** for inlining a SVG in the DOM so its color can change with the theme, add a suffix "-inline" to its filename (e.g. logo-inline.svg), again store it anywhere in the `public` folder and make sure the SVG doesn't have colors set on paths and that there's no conflicting `fill="none"` attributes. If there's no logo provided then the `title` of the website you set will be displayed instead |
| `exif`  | `Boolean` | If `true`, it displays EXIF metadata of pictures on their post page, if such metadata exist |
| `shop_link`  | `String` | Label of the link to buy prints |
| `form_url`  | `String` (URL pattern) | URL to a third party service where to send contact form's data |
| `form_sent_page`  | `String` (slug pattern) | Relative path to the page where to send visitors once the contact form has been successfully submitted |

## Social networks

| Key  | Value | Description |
| ------------- | ------------- | ------------- |
| `banner`  | `String`  | Path to your site banner (any image format that can be displayed in a HTML `img` tag). It can be anywhere in the `public` folder or even remote. This image will only be used in [OpenGraph](https://ogp.me/) tags unless you decide to use it somewhere else | 
| `socials.networkName`  | `String` | Name of the social network |
| `socials.networkLink`  | `String` | Link to your profile for that specific network. If empty `""`, it will be ignored |


> [!TIP] 
> If needed you can add an unlisted social network. To do so you will need to add its own SVG icon in the `public/img/sprite` folder and name that SVG file exactly as the **key** you added there.
