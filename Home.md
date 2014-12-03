<table><tr>
<td><img src="https://raw.githubusercontent.com/uit-no/wiki/master/images/navnetrekk_128x152.png"/></td>
<td><h1>UiT The Arctic University of Norway's GitHub organization</h1></td>
</tr></table>

We publish some of our open source projects here.


## Publishing guidelines

In order to publish your work here, you need a license, copyright notice, and attributions to third-party works in place. You also need a git repository to push to. For it to appear here, you need to have a GitHub account which should become a member of our GitHub "organization". If you end up hosting your work in two or more online repositories (for example one on source.uit.no and one here), you can consider different strategies for how to deal with them without confusion and chaos.

In the following, we provide a little bit of guidance with all of this.


### Picking a license

*Disclaimer: we're not lawyers. The following is not legal advice, just a starting point to help you make an informed decision.*

You need to choose a license that fits your work and is **compatible with all licenses of libraries you link to or include** in your work. We place no restrictions on you which license(s) that should be, however, if the choice is yours, two widely used ones that we can recommend are the MIT license for "everything goes" works and the (A)GPLv3 if you want a more restrictive copyleft license.

The [MIT license](http://choosealicense.com/licenses/mit/) is a good pick when you want to place almost no restrictions on your work. People who build on your work have to credit you, and you can not be held liable for anything. That's it. Anybody can build on your work and sell the result as proprietary and closed-source software.

The [GPLv3](http://choosealicense.com/licenses/gpl-3.0/) is a more restrictive ["copyleft"](http://www.gnu.org/copyleft/copyleft.html) license that requires anybody who distributes or builds on your work to make its source available under the same terms. If your work is a server-side application, [consider](http://www.gnu.org/licenses/why-affero-gpl.html) to use the [AGPLv3](http://choosealicense.com/licenses/agpl-3.0/) instead. It is like the GPLv3, but has one additional clause: users who interact with the software over a network have the right to get its source ("network use is the same as distribution"). Note that commercial use of your work is never restricted.

The linked pages include instructions on how to apply the respective license to your work.

If you want to read more about open source licenses you can pick, good starting points are [Civic commons'](http://wiki.civiccommons.org/Choosing_a_License) and [GNU / FSF's](http://www.gnu.org/licenses/license-recommendations.html) guides. GitHub has also made a handy guide: [choosealicense.com](http://choosealicense.com/). Note that all of them recommend different licenses! Most licenses can roughly be placed into one of the two above outlined categories ("permissive" and "copyleft"), though, and luckily most licenses within a category are compatible with each other.


### Copyright notice

Your copyright notice should contain the names of all persons who are involved in development of your work, and the university. Example:

    Copyright (c) [year] [full name(s)], UiT The Arctic University of Norway

If people from other organizations are involved, then... you figure it out.


### Crediting third-party works you use or distribute

Most open-source licenses, both permissive and copyleft, require you to attribute the third-party work's copyright holders in some form in derived works. We find surprisingly little solid information on the net on how to do this correctly, and again, we're not lawyers, but the following practices very likely get you covered:

* credit third-party libraries you use in your README file, for example in an "Acknowledgements" section. Include links to their web pages. This is often seen and probably more than enough to satisfy most attribution requirements. (You might even get away with less, but visibly crediting other people's works that help you along is certainly good practice.)
* the most commonly seen practice to attribute third-party works in programs or web apps is to include the attributions in the program's "About" dialog (or page).


### GitHub account

Have one. Or [make one](https://help.github.com/articles/signing-up-for-a-new-github-account/). Name doesn't matter. Free account is fine.


### Membership in "UiT-ITA" on GitHub

Once you have a GitHub account, you have to be invited to the organization (it is not possible to apply for membership). Just contact one of the guys mentioned in ["Help!"](#help) below and we add you.


### Repositories in our GitHub organization

You can either create a new repository from within the organization, or you can "transfer ownership" of an existing GitHub repository to the organization (use "UiT-ITA" as username to transfer ownership to). 


### Strategies to deal with multiple repos (e.g. one on source.uit.no, one here)

How you use your repositories here is up to you. You could use this place as your "origin" you push to all the time, or you could push only certain branches occasionally, or you could set up a hook on source.uit.no that pushes changes here automatically. We are not aware of really good "best practices" that we could recommend here. Suggestions are welcome!


## Help!

Go ask (in no particular order) Lars Tiede, Jonas Juselius, or Ole Martin Bjørndalen.