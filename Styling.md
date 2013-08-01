I've provided *some* default styling in __main.css__ in the __css/__ folder. This could be seen as an example, or a basis for your own styles. If you empty the file before you start, I won't be offended! I have only included what I find useful.

- `<body>` has its line height expanded and color set to the `{color:Body Text}` variable from the HTML file
- All inline media types align vertically central with text
- Wrap `<blockquote>` content in curly quotes (IE8+).
    * For IE8- alternative, use `&ldquo;` and `&rdquo;` either side of `{Quote}` in the HTML and remove the CSS
- Disallow horizontal textarea resizing

To allow custom CSS through the Advanced section of the customization screen, you need to place a `{CustomCSS}` block variable at the end of your CSS. I have included this as an example.

You may wish to provide your CSS as an external file using [Tumblr's static file upload](http://www.tumblr.com/themes/upload_static_file), which is fine, but you should know that variables contained in external stylesheets __cannot__ be read by the theming engine. To get around this, you can provide the customizable CSS in a `<style>` tag, then include the rest in another file, but I usually go for the 'all or nothing' approach.

### A note about Sass
[Sass](http://sass-lang.com) is great, lets be honest. However, Sass doesn't like the use of the Tumblr variables as property values, as it treats them like [nested properties](http://sass-lang.com/docs/yardoc/file.SASS_REFERENCE.html#nested_properties). The only workaround I have found for this so far is to wrap the variable in quotes, then use the built-in `unquote()` function to output the literal string:

    body {
        color: unquote('{color:Body Text}');
    }

Yes, it's dumb, but it works!

As for the `{CustomCSS}` variable, you'll simply have to declare it at the end of your compiled CSS or the botttom of the generated `<style>` tag after you build.

[[&larr; Back to the index|Home]]
