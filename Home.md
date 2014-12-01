# The IT department's GitHub organization

We publish our open source projects here.


## Publishing guidelines

In order to publish your project here, you need a license and copyright notice in place, and a git repository to push to. For the repository to appear here, you need to have a GitHub account which should become a member of our GitHub "organization". If you end up hosting your project in two or more online repositories (for example one on source.uit.no and one here), you can consider different strategies how to deal with them without confusion and chaos.

In the following, we provide a little bit of guidance with all of this.


### Picking a license

*Disclaimer: we're not lawyers. The following is not legal advice, just a starting point to help you make an informed decision.*

You need to choose a license that fits your project and is **compatible with all licenses of libraries you link to or include** in your product. We place no restrictions on you which license that should be, however, if the choice is yours, two widely used ones that we can recommend are the MIT license for "everything goes" projects and the (A)GPLv3 if you want a more restrictive copyleft license.

The [MIT license](http://choosealicense.com/licenses/mit/) is a good pick when you want to place almost no restrictions on your product. People who build on your product have to credit you, and you can not be held liable for anything. That's it. Anybody can build on your work and release the result as proprietary and closed-source software.

The [GPLv3](http://choosealicense.com/licenses/gpl-3.0/) is a more restrictive ["copyleft"](http://www.gnu.org/copyleft/copyleft.html) license that requires anybody who distributes or builds on your product to make its source available under the same terms. Commercial use is of course still allowed. If your product is a server-side application, [consider](http://www.gnu.org/licenses/why-affero-gpl.html) to use the [AGPLv3](http://choosealicense.com/licenses/agpl-3.0/) instead. It is like the GPLv3, but has one additional clause: users who interact with the software over a network have the right to get its source ("network use is the same as distribution").

The linked pages include instructions on how to apply the respective license to your work.

If you want to read more about open source licenses you can pick, good starting points are [Civic commons'](http://wiki.civiccommons.org/Choosing_a_License) and [GNU / FSF's](http://www.gnu.org/licenses/license-recommendations.html) guides. GitHub has also made a handy guide: [choosealicense.com](http://choosealicense.com/). Note that all of them recommend different licenses! Most licenses can roughly be placed into one of the two above outlined categories ("permissive" and "copyleft"), though, and luckily most licenses within a category are compatible with each other.

If you have no idea which kind of license is appropriate for your project, one rule-of-thumb is: the larger the contribution of your project, the more reason you have to lean towards a more restrictive "copyleft" license.


### Copyright notice

Your copyright notice should contain the names of all persons who are involved in development, and the university. Example:

    Copyright (c) [year] [full name(s)], University of Tromsø - The Arctic University of Norway

If people from other organizations are involved, then... you figure it out.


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