- [Getting started with the BiPS website](#getting-started-with-the-bips-website)
- [Helpful Software Utilities](#helpful-software-utilities)
- [Editing in browser - small changes ONLY](#editing-in-browser---small-changes-only)
- [Setting up for development](#setting-up-for-development)
- [Step 1: Clone the bipgatech.github.io repo](#step-1-clone-the-bipgatechgithubio-repo)
- [Step 2: Clone the wiki for good measure](#step-2-clone-the-wiki-for-good-measure)
- [Install Prerequisites](#install-prerequisites)

# Getting started with the BiPS website

So you want to edit the website? That's great! The setup is the hardest part, then the editing is very easy. Here's how I set it up. I am using a Macbook Pro running 10.15.7 at the time of this tutorial.

**Links Index:**

- [BiPS home page](https://bipsgatech.github.io/)
- [BiPS wiki](https://github.com/bipsgatech/bipsgatech.github.io/wiki)
- [BiPS test page](https://bipsgatech.github.io/bipstest.github.io/)
- [BiPS home page source](https://github.com/bipsgatech/bipsgatech.github.io)
- [BiPS test page source](https://github.com/bipsgatech/bipstest.github.io)

# Helpful Software Utilities

- [VS Code](https://code.visualstudio.com/) is a lovely text editor. I use it for website and wiki editing (I'm using it right now! I also maintain most of my personal research code documentation in VS Code and it makes my life easier)
- VS Code extensions: If you're going to use VS Code, here's a selection of extension that are great (please add as you find more!)
  - [Markdown All in One](https://marketplace.visualstudio.com/items?itemName=yzhang.markdown-all-in-one) - an absolute MUST for markdown editing in VS Code
  - [Paste Image]((https://marketplace.visualstudio.com/items?itemName=mushan.vscode-paste-image)) *extremely* nice utility. Allows you to copy paste images directly into your markdown files like you can in a regular text editor. Saves a copy of your image in a dedicated folder.

- [Sourcetree](https://www.sourcetreeapp.com/) is a great GUI for Git. If you are new to Git, trying to do anything fancier than a simple push and pull, or running windows - this utility makes dealing with Git a lot easier.

# Editing in browser - small changes ONLY

For thinks like updating the journal club page, adding more news etc, you can edit website pages directly in the browser on github, just navigate to the file and click "edit this file". Markdown is mostly just text, but there are a few bits of syntax you will want to know. Here's one [cheatsheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet) for that. Github has a "Preview" view you can select to see how your changes will render, but it's not the best. I recommend writing your changes in a nicer editor with live preview like VS Code (see above) and then copy-pasting.

When you are done with your changes, you can press the commit button (write a commit message first!). Be aware YOUR CHANGES WILL BE LIVE ON THE WEBSITE. So do go check to make sure everything came out ok. If this alarms you, there is also a [test bips website](https://github.com/bipsgatech/bipstest.github.io) for this very reason. You can try out your edits there first before adding them to the main page.

# Setting up for development

For the website to function at its best, there should always be at least one BiPS member who has the whole development pipeline set up. Even if major changes don't need to be made, occasionally there will be a git mess that needs to be cleaned up, or the test site should be refreshed now and then to keep it relevent.

# Step 1: Clone the bipgatech.github.io repo

![](Images/2021-04-30-08-29-57.png)

You can do this in the terminal or using sourcetree (or some other GUI, Github has their own):

![](Images/2021-04-30-08-34-56.png)

# Step 2: Clone the wiki for good measure

[BiPS Wiki](https://github.com/bipsgatech/bipsgatech.github.io.wiki.git)

Documentation is the life blood of good code! If you are going to edit the website, keep the wiki updated! You can edit the wiki in the browser, but for the most efficient and pleasant experience I recommend cloning locally.`

# Install Prerequisites

See Jekyll's [documentation](https://jekyllrb.com/docs/installation/) about this. I'm following the [MacOS quickstart page](https://jekyllrb.com/docs/) for my install.

Jekyll is written in Ruby (see [Ruby 101](https://jekyllrb.com/docs/ruby-101/)). When I check my system's Ruby install, I find I have the "system" Ruby install that ships with OSX.

```
☁  bipsgatech.github.io [master] which ruby
/usr/bin/ruby
```

Generally speaking, [you don't want to use the system version of any programming language](https://www.freecodecamp.org/news/do-not-use-mac-system-ruby-do-this-instead/). With this Ruby version I run into issues with the first step of the jekyll install

```
☁  bipsgatech.github.io [master] gem install jekyll bundler
Fetching public_suffix-4.0.6.gem
Fetching colorator-1.1.0.gem
Fetching eventmachine-1.2.7.gem
Fetching http_parser.rb-0.6.0.gem
Fetching em-websocket-0.5.2.gem
Fetching i18n-1.8.10.gem
Fetching addressable-2.7.0.gem
Fetching concurrent-ruby-1.1.8.gem
Fetching ffi-1.15.0.gem
Fetching sassc-2.4.0.gem
Fetching jekyll-sass-converter-2.1.0.gem
Fetching rb-fsevent-0.10.4.gem
Fetching rb-inotify-0.10.1.gem
Fetching listen-3.5.1.gem
Fetching jekyll-watch-2.2.1.gem
Fetching kramdown-2.3.1.gem
Fetching kramdown-parser-gfm-1.1.0.gem
Fetching liquid-4.0.3.gem
Fetching mercenary-0.4.0.gem
Fetching forwardable-extended-2.6.0.gem
Fetching pathutil-0.16.2.gem
Fetching rouge-3.26.0.gem
Fetching safe_yaml-1.0.5.gem
Fetching unicode-display_width-1.7.0.gem
Fetching jekyll-4.2.0.gem
Fetching terminal-table-2.0.0.gem
ERROR:  While executing gem ... (Gem::FilePermissionError)
    You don't have write permissions for the /Library/Ruby/Gems/2.6.0 directory.
```

I don't want to deal with this, so I'm going to start fresh, following [this](https://stackify.com/install-ruby-on-your-mac-everything-you-need-to-get-going/) guide, starting at step three because I already have [homebrew installed](https://brew.sh/) for package management.

Homebrew is nice and alerts me that, though I installed Ruby, I don't yet have it set to default. 

```
ruby is keg-only, which means it was not symlinked into /usr/local,
because macOS already provides this software and installing another version in
parallel can cause all kinds of trouble.

If you need to have ruby first in your PATH, run:
  echo 'export PATH="/usr/local/opt/ruby/bin:$PATH"' >> ~/.zshrc
```

So if I ran `which ruby` again I would get the same system Ruby. I'll place this version first in my path by running the command they helfpully provided.

```
☁  m4  echo 'export PATH="/usr/local/opt/ruby/bin:$PATH"' >> ~/.zshrc
☁  m4  exec zsh                                                      
☁  m4  which ruby
/usr/local/opt/ruby/bin/ruby
```

Now I see the correct ruby install. Now I'm ready to get Jekyll.

Mac ruby install

[Ruby install](https://www.moncefbelyamani.com/how-to-install-xcode-homebrew-git-rvm-ruby-on-mac/?utm_source=stackoverflow)

[Windows ruby install](http://jekyll-windows.juthilo.com/1-ruby-and-devkit/)

