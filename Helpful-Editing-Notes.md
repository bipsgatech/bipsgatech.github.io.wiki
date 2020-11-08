# Various Notes for Website Editing

## Adding a new tab to the website

Page titles are created in `_data/navigation.yml`:  

```html
# main links
main:
  # - title: "Quick-Start Guide"
  #   url: https://mmistakes.github.io/minimal-mistakes/docs/quick-start-guide/
  # - title: "Sample Posts"
  #   url: /year-archive/
  # - title: "Sample Collections"
  #   url: /collection-archive/
  # - title: "Sitemap"
  #   url: /sitemap/
  - title: "Home"
    url: /
  - title: "About Us"
    url: /about
  - title: "Journal Club"
    url: /journal-club
  - title: "Resources"
    url: /resources
```
The first part of the tag, `href="{{ site.baseurl }}/"` deliniates what the url to the tab will be. The second part, i.e `Home`, is what the title of the tab will be.

## Adding a page under a new tab

Now that a tab has been created, it needs to point to something. [This commit](https://github.com/bipsgatech/bipsgatech.github.io/commit/8493a4d67c78577ddb3b5729250bfe1eae408e78) is an example of creating a new page. 

The page should be added in the `_pages` directory, and should be a markdown file (this is the beauty of static site generation. After everything is setup, all you have to do is edit markdown files.) Any of the examples in the _pages directory can be checked for an example.

## Making tables in markdown

I made the journal club table using an [automatic table generator](https://www.tablesgenerator.com/markdown_tables#). For adding subsequent tables, writing in by hand might be ok.

## Side by side pictures and text

All our markdown files get translated into html before they are served through the site. Adding features that aren't built in to markdown involves using some .html. My current solution for side-by-side image and text rendering is to use an html format called `_includes/floatimage.html`. This file must be included in the markdown file you want to add this formatting to as:

```
{% include floatimage.html image_path="/images/Bips_executive.png" image_width="400px"%}
```

## Photos on the website

One thing to consider with photos on the website is relative sizing. For bio photos for example, I scaled them all to be the same width in fiji by going to `image>adjust>size`. Bicubic scaling will typically yield the best results with natural light images. This may need to be revisited and thought about more for displaying data images.

## Changing the browser tab icon

This can be done in the `default.html` file:

```html
    <link rel="icon" type="image/png" sizes="35x35" href="{{ site.baseurl }}/images/Microscope.png">
```

## BiPS Icon top left

The icon on the top left page is set in the `_config.yml` file:

```markdown
avatar: /images/BiPS_logo.png
```
The properties are set in  `assets/style.scss`

```css
.site-avatar {
  float: left;
  width: 100px;
  height: 100px;
  margin-right: 15px;

  @include mobile {
    float: none;
    display: block;
    margin: 0 auto;
  }

  img {
    border-radius: 5px;
  }
}
```

## Header Position

`style.css`, padding is left side padding

```css
h1 {
  font-size: 40px;
  padding:  0px;
  a {
    color: inherit;
  }
}
```

## Black Bar

The black bar that appears at the top of the page can be edited in `style.css`.

```css
#bar {
    background: #000;
    height: 7px;
    background-size: cover;
    background-position: left 60%;
    position: fixed;
    top: 0;
    width: 100%;
    overflow: hidden;
    z-index: 1000;
}
```