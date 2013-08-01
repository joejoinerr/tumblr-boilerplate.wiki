The `index.html` is the main template file, and the one that will become the custom theme that you can paste into the 'Edit HTML' box in the Customize area of your Tumblr blog. Here's a breakdown of each of the parts:


## Document `<head>`
`<meta http-equiv="X-UA-Compatible" content="IE=edge">` forces Internet Explorer to use it's most up to date rendering engine.

The `<title>` tag includes queries to selectively display a relevant title relating to whatever page is currently being viewed. Each `{block}` creates it's own content using the `{Variable}` inside, plus a separator character. I have used a space hyphen but you can choose your own.

`{block:Description}` ensures that the meta description tag is only included if there is a custom description set in the blog's Customize panel.

The viewport meta tag tells mobile devices to display the content at 100% zoom relative to the screen width.

Appearance options are custom meta tags which create dropdowns, color pickers and text inputs in the Customize panel of each blog to edit the default appearance. You should then use corresponding variables as property values in your CSS to map these options, like so:

    body {
        color: {color:Body Text};
    }

A default is set with the content attribute. Check out [the Tumblr docs](http://www.tumblr.com/docs/en/custom_themes#appearance-options) for further explanation and even more options.

`<link rel="shortcut icon">` references the tiny, 16&times;16 bookmark-able icon, discovered automatically by the `{Favicon}` variable.

Following that is a link to the RSS feed for your blog.

The build comment wrapping the link to the main stylesheet is a reference for the Grunt build script. Tumblr can't access variables when they are stored in external files, so to work around this you need to put all your CSS inside a `<style>` tag. However, working with CSS inside a HTML is tiresome and annoying, and some editors rely on the file scope to use special functions. The script allows you to edit CSS in an external file and import it into the HTML automagically. [[Read more about the Grunt script &rarr;|Grunt build script]]

### Included libraries
Tumblr Boilerplate comes bundled with some external libraries served with [cdnjs](http://cdnjs.com), the free content delivery network for code libraries. 

- [Normalize.css](http://necolas.github.com/normalize.css/) fixes cross-browser default styling inconsistencies.
- [html5shiv](https://code.google.com/p/html5shiv/) uses Javascript to allow older versions of Internet Explorer to recognise and style the newer HTML5 elements like `<header>` and `<section>`. This is wrapped in a conditional comment to load in only IE8-.


## Header
The masthead element has an ID acting as a page anchor, a class of `.site-header` for styling and the addition 'banner' [ARIA role](http://alistapart.com/article/aria-and-progressive-enhancement).

Inside is the main link to your blog's front page, plus a `<nav>` container for custom pages, queried using `{block:HasPages}`.


## Posts Loop
Inside the [`<main>` element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/main) (new in HTML5), you'll find the posts loop, wrapped in a reverse ordered list. Why reversed? Well, post #1 isn't the post you published most recently, it's the one you published first, so it only makes sense. It's likely that you'll hide the numbering with CSS, but of course the attribute will still be machine-readable.

Each post type is then queried and contained in a single `<li>`. Inside the list items are `<article>`s with an object class followed by a post type object modifier class (the correct modifier is added by querying using Tumblr `{block}`s) in true [BEM](http://csswizardry.com/2013/01/mindbemding-getting-your-head-round-bem-syntax/) style.

The other common feature covering all post types is the metadata-containing post footer. Tumblr Boilerplate only displays the date as a permalink, but you can also choose to display like/reblog buttons, post tags and more. Check out the [official theme docs](http://www.tumblr.com/docs/en/custom_themes) for more info.

The less common Panorama and Answer post types are not included in the Boilerplate, but you can add them if you need them. Simply format them using a similar style.

Each of the following post types then fills out the content of the post:

### Text posts
The most simple of the post types, they contain only the title (if one exists&mdash;`{block:Title}` checks for this) acting as a permalink, and the post content.

### Photo posts
Tumblr Boilerplate serves the 500px version of images to save bandwidth and reduce loading time, but you can provide the hi-res version by using `{PhotoURL-HighRes}` in the `src` attribute.

Photos (and other media posts) are wrapped in `<figure>` tags to qualify the use of the semantic `<figcaption>`. Media captions use the `.caption` object class name with a modifier denoting the type of caption.

### Photoset posts
In a similar manner to photos, photosets and their captions are rendered inside `<figure>` tags. However, the entire photoset can be embedded using the `{Photoset-500}` block. [Other sizes are available](http://www.tumblr.com/docs/en/custom_themes#photoset-posts).

### Quote posts
Quote text is pulled in using a variable and wrapped in the standard `<blockquote>` tag. Quote marks are added with CSS pseudo-elements and the `quotes` property.

Sources are preceded by an em dash (&mdash;), as standard practice. Quote posts also use the `<figure>` construction.

### Link posts
Links are simply `<a>` tags classed for custom styling. The `{Target}` variable adds the required attribute if 'Open links in a new window' is set in the blog settings.

Link descriptions are contained in just a `<div>`, but can be styled the similar to media captions thanks to the `.caption` object.

### Chat posts
Chat post titles are display the same as text post titles.

Chat logs are shown in lines as unordered list items. The bullets can be removed with CSS. Lines and labels (e.g. the name of the person speaking) are classed as elements of the `.chat-log` object and can be styled accordingly.

### Audio posts
Another media type under the `<figure>` construction. The audio itself is embedded using Tumblr's own audio player. You can opt to use a native audio player, but I have found Tumblr's to be more reliable.

### Video posts
The video post's layout is exactly the same as the audio post. Videos are shown in a lightbox, but this can be disabled by using `{VideoEmbed-500}` instead.


## Pagination
Pagination and the links within are conditionally loaded using blocks, depending on how many posts you have on your blog and how many are displayed per page. 

Links are classed as elements of the `.pagination` object.

[[&larr; Back to the index|Home]]
