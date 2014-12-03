![](https://raw.githubusercontent.com/uit-no/wiki/master/images/navnetrekk_128x152.png)
# UiT The Arctic University of Norway's GitHub organization

We publish some of our open source projects here.


## Publishing guidelines

In order to publish your work here, you want to have a license, copyright notice, and attributions to third-party works in place. You also need a git repository to push to. For it to appear here, you need to have a GitHub account which should become a member of our GitHub "organization"; then, you can create or move repositories in the organization. If you end up hosting your work in two or more online repositories (for example one on [source.uit.no](https://source.uit.no/) and one here), you can consider different strategies for how to deal with them without confusion and chaos.

In the following, we provide a little bit of guidance (not instructions you have to follow to the letter) with all of this. Don't worry, it's not hard.


### Picking a license

*Disclaimer: we're not lawyers. The following is not legal advice, just a starting point to help you make an informed decision.*

You need to choose a license that fits your work and is **compatible with all licenses of libraries you link to or include** in your work. We place no restrictions on you which license(s) that should be, however, if the choice is yours, two widely used ones that we can recommend are the [MIT license](http://choosealicense.com/licenses/mit/) for "anything goes" works and the ([A](http://choosealicense.com/licenses/agpl-3.0/))[GPLv3](http://choosealicense.com/licenses/gpl-3.0/) if you want a more restrictive copyleft license.

[More about licenses you can choose](More-about-licensing-options)


### Copyright notice

Your copyright notice should contain the names of all persons who are involved in development of your work, and the university. Example:

    Copyright (c) [year] [full name(s)], UiT The Arctic University of Norway

If people from other organizations are involved, then... you figure it out.

The copyright notice should appear in your README file. If your work is a program or web app, it should also appear in its "about" dialog or page. Depending in the license you choose, you might also have to put it in the license's file. Although not necessary, many developers also put the copyright notice at the beginning of every source file.


### Crediting third-party works you use or distribute

Most open-source licenses, both permissive and copyleft, require you to attribute the third-party work's copyright holders in some form in derived works. We find surprisingly little solid information on the net on how to do this correctly, and again, we're not lawyers, but the following practices very likely get you covered:

* credit third-party libraries you use in your README file, for example in an "Acknowledgements" section. Include links to their web pages. This is often seen and probably more than enough to satisfy most attribution requirements. (You might even get away with less, but visibly crediting other people's works that help you along is certainly good practice.)
* the most commonly seen practice to attribute third-party works in programs or web apps is to include the attributions in the program's "About" dialog (or page).


### GitHub account

Have one. Or [make one](https://help.github.com/articles/signing-up-for-a-new-github-account/). Name doesn't matter. Free account is fine.


### Membership in "uit-no" on GitHub

Once you have a GitHub account, you have to be invited to the organization (it is not possible to apply for membership). Just contact one of the guys mentioned in ["Help!"](#help) below and we add you.


### Repositories in our GitHub organization

You can either create a new repository from within the organization, or you can "transfer ownership" of an existing GitHub repository to the organization (use "uit-no" as username to transfer ownership to). 


### Strategies to deal with multiple repos (e.g. one on source.uit.no, one here)

How you use your repositories here is up to you. You could use this place as your "origin" you push to all the time, or you could push only certain branches occasionally, or you could set up a hook on source.uit.no that pushes changes here automatically. We are not aware of really good "best practices" that we could recommend here. Suggestions are welcome!


## Help!

Go ask (in no particular order) Lars Tiede, Jonas Juselius, or Ole Martin Bjørndalen.