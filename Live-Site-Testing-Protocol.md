# Live Test Site Protocol

**Purpose of protocol**: Edits to the BiPS website need to be tested before they can be added to the live site. To avoid a lot of git wrangling and all members needing to set up a local jekyll environment, edits to the website can be tested live in a test site that will also be hosted out of the the BiPS github.

## Setup steps for live test website

1. The live test site will be created by a method analogous to [forking](https://help.github.com/en/enterprise/2.20/user/github/getting-started-with-github/fork-a-repo) the original repository.
   - This is not really a standard use of git, so there are different opinions about the best way to accomplish this. I got some ideas from [this](https://stackoverflow.com/questions/3772684/how-can-i-fork-my-own-github-repository) stackoverflow. I'm going to try the suggestion by "lwazaru", which isn't an conventional fork in git, but sets a test site as `origin master` and the original site as `upstream master`. This should allow us to make changes to `origin` and push them to `upstream` when we are happy.
   - This protocol will need to be tweaked a little bit to make the test `origin` repo an actual github pages source repo. This is explained [here](https://pages.github.com/).

1. The test website was created through the following steps, this protocol could be followed again to make multiple test versions for different types of changes if needed.  
    - A new repository was initialized in github with the name [`bipstest.github.io`](https://github.com/bipsgatech/bipstest.github.io). The name is to make sure that a github pages site for this repo will work.
    - I cloned this repository onto my local machine:
        ```
        git clone https://github.com/bipsgatech/bipstest.github.io.git
        ```
    - I added the original bips website as `upstream`.
        ```
        git remote add upstream https://github.com/bipsgatech/bipsgatech.github.io.git
        ```
    - I pulled the `upstream master` into the testing repo  

        ```
        git remote add upstream https://github.com/bipsgatech/bipsgatech.github.io.git
        ```
    - I pushed this to the test repository `origin master`. You will be prompted for the bips github password.
        ```
        git push origin master
        ```
    - In github I had to go into [settings](https://github.com/bipsgatech/bipstest.github.io/settings) and enable GitHub Pages as discussed [here](https://help.github.com/en/github/working-with-github-pages/creating-a-github-pages-site). *This could potentially be disabled when we aren't actively testing something, so there isn't a random bips mirror site out there*.
    - The page still didn't deploy right away so I tried a trick from [this](https://stackoverflow.com/questions/11577147/how-to-fix-http-404-on-github-pages) stack overflow - to trigger a rebuild by pushing an empty commit.
        ```
        git commit --allow-empty -m "Trigger rebuild"
        git push origin master
        ```
    - The test site is now deployed at https://bipsgatech.github.io/bipstest.github.io/.