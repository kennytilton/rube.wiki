I you are coming from the [previous exercise](https://github.com/kennytilton/rube/wiki/Program-your-phone-in-five-minutes) you have already done these first steps. If not..

I expect to be bashing away at the code and breaking things steadily, so the plan is to tag commits as I go and then reference them in prominent headers. Sadly, I see no way around `git pull origin master --tags` to get those (pulling alone has not worked for me, though I get all tags when I clone) so if you try checking out a tag and git does not know about it use that incantation to get the latest tags.

We begin by cloning the repository anywhere you like:
````bash
git clone https://github.com/kennytilton/rube.git
````
...moving into that directory:
```
cd rube
```
and _still on the master branch_ check out the _tag_ `qxiapreview`:
````bash
git checkout qiapreview
````
### Tag qxiapreview -- A qx.Mobile widget for your browser
Our first steps are incredibly easy. For me. We need to empower you in [qooxdoo mobile]([qx.Mobile](http://manual.qooxdoo.org/5.0.1/pages/mobile.html) ["Getting Started"](http://manual.qooxdoo.org/5.0.1/pages/mobile/getting_started.html)) and  by having you follow those links and work through their excellent starter tutorials. qooxdoo's is child's play if you already have Python installed and in your path. Cordova's almost killed me, but I am no Linux tooling fan.