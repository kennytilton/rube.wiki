We have two goals:

1. Get you programming your phone fairly easily.
1. Give you a feel for dataflow programming the Cells way.

Before diving in, some Jekyll & Hyde disclaimers to help you decide if you want to read further:

* _Jekyll:_ I have been coding exclusively in Common Lisp for over twenty years
* _Hyde:_ I have been coding Clojure for over two months; coding and style suggestions are extremely welcome
* _Jekyll:_ Common Lisp Cells is crazy mature and gets like one bug fix a year if that, and in creating Cells for Clojure I did a literal translation to inherit that reliability
* _Hyde:_ I did add some capabilities such as standalone Cells and Cell-specific observers and change detection so issues might arise
* _Jekyll:_ qooxdoo is terrific: clearly written, extensively featured, fast, and mature. If you have Python installed you can complete have their [qx.Mobile](http://manual.qooxdoo.org/5.0.1/pages/mobile.html) ["Getting Started"](http://manual.qooxdoo.org/5.0.1/pages/mobile/getting_started.html) running with like two commands, and their build process is not a process, it is one short command.  The desktop version supports this extensive [expert Algebra tutor web app](http://tiltonsalgebra.com).
* _Hyde:_ I _am_ seeing issues, such as drawers that do not mask underlying widgets or (in the case of the bottom drawer) are always open. Might be me because..
* _Jekyll:_ Issues aside, Qxia seems OK on the preview app we will be seeing shortly
* _Hyde:_ I am just hacking and slashing at Qxia to give Cells a stage on which to show its stuff, and will look at wrapping ReactJs or extending an existing Clojure+ReactJS solution to see if Cells is better off extending one of those. But Qxia will get its own Git repo/Clojar and further development if my public demands it
* _Jekyll:_ I think I can get you programming your cell phone in fifteen minutes (if you have Cordova already installed). I said five but you are developer, you know how it goes
* _Hyde:_ I have only done Cordova+Android. PhoneGap did not roll over for me where Cordova did. iOS is up next on my do list.

OK, let us begin. I expect to be bashing away at the code and breaking things steadily, so the plan is to tag commits as I go and then reference them in prominent headers. Sadly, I see no way around `git pull origin master --tags` to get those (pulling alone has not worked for me, though I get all tags when I clone).

Let us see if that works. We begin by cloning the repository anywhere you like:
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
We will walk through actually building an app for your mobile device shortly, but let us get the big picture first.

Please now open this file in your browser (I have tested Chrome and FireFox on Ubuntu), adjusting the path to match where you cloned the repo. Or do what I do: navigate to the index.html in my file browser and open it from there.
````
file:///home/kenneth/temp/rube/resources/identica/build/index.html
````
With luck we are both now looking at...

![Hello Mobile landing page](https://github.com/kennytilton/rube/blob/master/resources/identica/source/resource/identica/mmedia/hello-mobile-lander.png)

If not, I forgot to say...
> Please let me know of _any_ problems following this tutorial.

Speaking of problems, this is a long shot but if you have Cordova installed and have worked through their ["Creating your first app"](http://cordova.apache.org/docs/en/latest/guide/cli/index.html) successfully _on Android_, this might just let you play with the widget demo on your Android device (I have tested with a phone and tablet each a few years old).

Doing so is worth it: I find the app behaves better on the device than in a browser.

First...
````
Attach your Android device to a USB port on your computer.
````
Now starting from the `rube` directory at the bash prompt:
````bash
cd cordo
cordova run android
````

Give it a minute while it works up to sth like "LAUNCH SUCCESS" in the console, then keep an eye on your device. It can take twenty seconds or so to bring up the app.

You can also try the emulator, though that is so much harder I just use my device. The sequence I follow is, again starting from the `rube` directory at a bash prompt:
````bash
cd cordo
cordova emulate android
````

With luck a device emulator appears but nothing more. Now move to a different bash screen and similarly:
````bash
cd rube/cordo
cordova emulate
````

_Now_ after quite a delay you might see the app appear. 

And right away we see (as promised) a glitch, one that appears in the web version, an emulator, or on my phone: the carousel panels are a whisker more narrow than the carousel thinks. On the first panel I see a dozen pixels of the second along the right edge. When I swipe left (mouse or finger) to the second panel, that same region is clipped on the left. I burned thirty minutes trying to make this go away then just tossed it into [PivotalTracker](https://www.pivotaltracker.com/story/show/121597957) (another good place for bug reports).

#### A look under the hood
[Note that we are still on tag `qxiapreview`.]

If you have poked around a bit you have seem some terribly unsurprising connected behavior where one action effects something else. The main effort to date has been making peace with qx.Mobile in re all the things a good UI programmer needs to do, such as initializing a radio group to have other than the default (first) item selected when the user gets to the group, in turn so the Qxia programmer...may I digress?

> The spirit of all my many Cells Inside(tm) UI frameworks wrapping everything from Windows GDT to OpenGL to TCL/Tk and now qx.Mobile is to (a) make life vastly easier for the programmer (b) without getting between them and the wrapped library. (a) is achieved not just with the dataflow win, but also by hiding boilerplate and solutions to library quirks behind the Qxia API. (b) is achieved by otherwise exposing library features such that the library documentation also documents the wrapper: qx.Mobile classes and slots map isomorphically to Qxia types and keys. Anyway, the trivial behavior you see implemented in this widget demo tool does not reflect the work that has gone into solving for the developer the problems we face when trying to give the user a truly friendly experience. Now for that look under the hood.

#### The face that launched a thousand clicks
If you followed the hint on the landing page and clicked the face, you saw several things follow from the resulting UI event:
1. The face changed
1. The background color changed
1. The message above the face changed in style and content

Let us look at the code. Here are some notes to help you make sense of it:
* `me` is a shorter version of `this` or `self` and works the same
* `c-in` is a function that creates an input cell to be associated with a property of a `model`, which itself is pretty much just a map in an atom. Input cells are ones that can be set by procedural code, and are how we get data into our models. (It cannot be formulas all the way down.)
* `c?` produces a formula cell, one that calculates its first result when a model gets instantiated and then recalculates its value when other cells it consults change
* `group` is a macro that expands to `(qx-make ::qxty/m.Group ..etc..)` where "etc" includes the boilerplate for  gathering the following forms as children of the group
* keywords `css-class`, `mood`, `drawing`, and `listeners` are Qxia-specific
* `(md-get <model> <slot>)` is the property reader of a model that cooperates with the Cells plumbing. Look for that to be reduced to `(mgt <clot> <model>)` soon, but for now I do not want to hide so much as to make the mechanism opaque.

And now the code, en masse, but showing just the first two children of the group since the others do not follow the `mood` of the group in any way:

````javascript
    (group [:showBorder true
            :mood (c-in :whatever)] 

      (qx-make ::qxty/m.Html
        :css-class "face-label"
        :html (c? (let [m (md-get (:par @me) :mood)]
                    (case m
                      :happy "<h1>Hi mom!</>"
                      :sad "<i>Uh-oh</>"
                      "<h3>hmmmm...</>"))))

      (qx-make ::qxty/m.Canvas
        :name :picasso
        :width 175 :height 150
        :css-class (c? (case (md-get (:par @me) :mood)
                         :sad "cool"
                         :happy "hot"
                         :whatever "mild"))
        :drawing (c? (mood-face me))
        :listeners {"click"
                    (fn [e me]
                      (md-reset! (:par @me) :mood
                        (case (md-get (:par @me) :mood)
                          :sad :happy
                          :happy :whatever
                          :whatever :sad)))}))
````
As the preamble notes suggested, the above form returns an atom with (a) a map inside and (b) `meta` with `::qxty/m.Mobile` as the `:type`. Let us call such beasts "models of type m.Group". Code not shown will add this model as the child of some larger model, leading eventually up to a page (`m.NavigationPage`) and then our app (`m.Mobile`).

Aw, shucks, let us just look at the `group` macro (in tiltontec.qxia.macros):

````javascript
(defmacro group [[& my-args] & kids]
  `(tiltontec.model.core/make
     :type :tiltontec.qxia.types/m.Group
    ~@my-args
    :kids (tiltontec.model.core/c?kids ~@kids)))
````
This is a macro because `(c?kids...)` expands to `(c? (the-kids ...))` and `the-kids` adds a lot of value:

````javascript
(defmacro the-kids [& tree]
  `(binding [*par* ~'me]
     (remove nil? (flatten (list ~@tree)))))
````

OK, back to the fun stuff, the dataflow.

The only input to this simple model/spreadsheet is the mood of the group, and it starts out as `:whatever`:
````
    (group [:showBorder true
            :mood (c-in :whatever)] 
      ..etc..
````

Why is the background green?
````
      (qx-make ::qxty/m.Canvas
        ...
        :css-class (c? (case (md-get (:par @me) :mood)
                         :sad "cool"
                         :happy "hot"
                         :whatever "mild"))
````
...and over in our cleverly named `style.css` we have:
````css
.mild {
  background-color: forestgreen;
}
````
So as soon as canvas model springs to life it calculates its `css-class` and decides it is :mild since the :mood of the group is :whatever. Simple, right? 

No? How did recalculating a property actually change the css applied to our canvas? Enter observers, via the `observe` multi-method specialized on the model property name and type:

````javascript
(defmethod observe [:css-class ::qxty/qx.Object]
  [_ me new old _]
  (with-integrity [:client [:2-post-make-qx me]]
    (when-not (= old unbound)
      (let [oldv (ensure-vec old)]
        (let [lost (if new
                     (difference (set oldv)(set (ensure-vec new)))
                     oldv)]
          (when-not (empty? lost)
            (.removeCssClasses (qxme me)
              (clj->js (vec lost)))))))
    (when new
      (let [newv (ensure-vec new)]
        (let [gained (if (= old unbound)
                       newv
                       (difference (set newv)
                         (set (ensure-vec old))))]
          (when-not (empty? gained)
            (.addCssClasses (qxme me) (clj->js (vec gained)))))))))
````
What a lot of code to, when something's `:css-class` changes, to remove lost classes and add the gained. But it is done and we can forget it and just declaratively compute our CSS classes.



