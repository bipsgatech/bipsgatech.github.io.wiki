# Jekyll Resources

[Our website](https://bipsgatech.github.io/) is written within a Jekyll framework. Here are some resources to help with understanding how Jekyll works in order to develop and maintain the website. Jekyll essentially works by converting markdown files to HTML, which allows for easy editing and adding of posts, as well as a large amount of customization without much complexity.

- [Here's](https://jekyllrb.com/tutorials/orderofinterpretation/) an overview how Jekyll works under the hood i.e. the order the variables are interpreted within the static site generator.

>Any file that contains a YAML front matter block will be processed by Jekyll as a special file. The front matter must be the first thing in the file and must take the form of valid YAML set between triple-dashed lines.

- What is [front matter](https://jekyllrb.com/docs/front-matter/)

>Jekyll’s main job is to convert your raw text files into a static website. It does this by rendering Liquid, Markdown, and other transforms as it generates the static HTML output.
>In this conversion process, it’s important to understand Jekyll’s order of interpretation. By “order of interpretation,” we mean what gets rendered, in what order, and what rules get applied in converting content.
>If an element isn’t converting, you can troubleshoot the problem by analyzing the order of interpretation.

- How to set up ["Jekyll Collections"](https://jekyllrb.com/docs/collections/), first found in [this](https://stackoverflow.com/questions/33163141/jekyll-pagination-on-multiple-pages) stackoverflow question.

- [Pagination in Jekyll](https://jekyllrb.com/docs/pagination/)

- [Includes](https://jekyllrb.com/docs/includes/) in Jekyll