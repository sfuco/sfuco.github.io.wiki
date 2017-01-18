# Developer Guide

## Rules
The current version of the website that's viewable by the public (we'll call this the *live* site) runs on the code that's on the *master* branch of the sfuco Github repository. As a developer, you'll be able to work with this code to make changes to the site. However, because changing *any* code has the potential to wreak havoc on the live site, the most important rule is:

> **YOU MUST TEST AND ENSURE THAT YOUR CHANGES WORK LOCALLY BEFORE PUSHING TO THE REPOSITORY.**

To learn how to run the site on a local development environment, read below.

## Getting Started
### Tools
You'll need the following tools on your local machine to work on the site:
- A text editor (of course!) [Atom] is a nice one if you don't have one yet
- [Jekyll] (and all its prerequisite dependencies)
- [Git](https://git-scm.com/)

### Getting the code
The repository URL is https://github.com/sfuco/sfuco-site. 

*still writing this*

## Running The Site Locally
### What's Jekyll For?
(If you don't care why we use it, skip to the next section)
Jekyll is used to generate a local instance of the site. This means that you can see and interact with the site without even being online! You might ask why you can't just open the various .html files in a browser to see what's going on. This won't work because in order to make things more organized and efficient, special code has been integrated into the ordinary html/css, which are usually just for static structure (i.e. appearance). These include [templates](https://jekyllrb.com/docs/templates/) and [tags](http://shopify.github.io/liquid/tags/control-flow/) which make it possible for the html/css to be more dynamic. 

A concrete example of this in use is in the news section - without this, if someone wanted to add a new news post in the site, they'd have to go into the raw html and actually write markup for the post. This looks like:

![markup](https://github.com/sfuco/sfuco-site/blob/master/img/doc/post.png)

Not very appealing to non-devs! Not to mention, having them go into the source code is a big liability. Instead, we can use Jekyll and templating to make it possible for them to just write plain text files (outside of the source code) as shown in the [contributor guide]() which then gets automatically converted into the intimidating code above - neat.

### Running Jekyll
Assuming you have Jekyll up and running, navigate to the root directory of the sfuco-site project that you cloned. The contents should look like what's shown here:

![folder](https://github.com/sfuco/sfuco-site/blob/master/img/doc/folder.png)

Once in the directory, run the command

> jekyll serve --watch

If you're running Jekyll on Windows, or bash on Windows, you'll need to run it with this additional flag:

> --force_polling

If everything worked successfully, you should see the following:

![jekyll](https://github.com/sfuco/sfuco-site/blob/master/img/doc/jekyll_start.png)

This means that Jekyll is now running a local server hosting the site. You can access this by opening a browser and navigating to 

> localhost:4000

You can work on the code while the server is still running. Since we included the --watch flag, changes should be updated automatically and will show up when you refresh the page.

To stop the server, just hit ctrl-c.

If you'd like more information about using Jekyll, check out their [documentation](https://jekyllrb.com/docs/usage/).

