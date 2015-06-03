# Preamble

We aim to welcome all contributions with unconditional love.

What we mean by that is illustrated in this mindmap, and we hope the image is a useful first step toward making our project easier to understand, access, and work with.

![Unconditional Love](http://metameso.org/~joe/unconditional_love.png)
<span style="text-align:right;">[[source](https://coggle.it/diagram/VVofxTk2IWpKt7y3)]</span>

You'll probably have some questions in mind after looking at that.  Great!

# Nontechnical: Getting to know us.

The easiest way to get started would be to join one of our weekly hangouts.
For a quick view of our current priorities, please read the [Distributed Roadmap](http://peeragogy.github.io/distributed_roadmap.html) page in the handbook.

# Semi-technical: Making an edit.

First, join Github if you have not done so already.  Have a look at https://github.com/Peeragogy/Peeragogy.github.io which is the back end of our site.

Fork the page via the "Fork" button in the upper right on
https://github.com/Peeragogy/Peeragogy.github.io and make then changes
in your own version, then send pull requests and they can be merged.
You can do all of this online through the Github interface!
Browse to the file you want to edit, for example:
https://github.com/USERNAME/Peeragogy.github.io/blob/master/a_specific_project.md
Click the "pencil icon" in the grey bar across the screen.

Once you've made the change you'll have to submit a pull request.  Note: for us to include changes, you'll have to agree to our license in writing.  Alternatively, if you want to be more active in making or reviewing changes from others, we can give you direct access to the peeragogy.github.io backend.

# Technical: Editing via commandline.

```
git clone https://github.com/Peeragogy/Peeragogy.github.io  [or your fork]
[edit .md files]
git commit -a -m "describe changes"
git push
[some time later]
git pull
[edit .md files]
git commit -a -m "describe new changes"
git push
[repeat]
[If working in a fork, send pull requests from time to time.]
```

If you want to *preview* changes to see how they will look on the site
before you push them, you can install Jekyll and build the site locally.

The setup steps are:

```
gem install github-pages
gem install bundler
gem install execjs
gem install therubyracer
```

And then, from the top-level directory, when you want to preview, run:

```
bundle exec jekyll serve
```

Browse to `http://0.0.0.0:4000/`.  Read the Jekyll docs for more information.
