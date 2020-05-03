# Website Structure

## Home Page
The home page content can be edited by changing index.md in the main folder of the repository.

## Tab content
Tab names can be edited under `_layouts>default.html`:

```html

            <nav>
              <a href="{{ site.baseurl }}/">Home</a>
              <a href="{{site.baseurl  }}/about-us">About Us</a>
              <a href="{{ site.baseurl }}/blog">Blog</a>
              <a href="{{ site.baseurl }}/events">Events</a>
              <a href="{{ site.baseurl }}/search">Search</a>
              <!-- <a href="{{ site.baseurl }}/about">About</a> -->
            </nav>

```