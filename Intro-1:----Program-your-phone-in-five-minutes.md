We have two goals:

1. Get you programming your phone fairly easily.
1. Give you a feel for dataflow programming the Cells way.

Before diving in, some Jekyll & Hyde disclaimers to help you decide if you want to read further:

* _Jekyll:_ I have been coding exclusively in Common Lisp for over twenty years
* _Hyde:_ I have been coding Clojure for over two months; coding and style suggestions are extremely welcome
* _Jekyll:_ Common Lisp Cells is crazy mature and gets like one bug fix a year if that, and in creating Cells for Clojure I did a literal translation to inherit that reliability
* _Hyde:_ I did add some capabilities such as standalone Cells and Cell-specific observers and change detection so issues might arise
* _Jekyll:_ qooxdoo is terrific: clearly written, extensively featured, fast, and mature. If you have Python installed you can complete their [qx.Mobile](http://manual.qooxdoo.org/5.0.1/pages/mobile.html) ["Getting Started"](http://manual.qooxdoo.org/5.0.1/pages/mobile/getting_started.html) exercise in like three steps and their build process is not a process, it is one short command. The desktop version supports my extensive [expert Algebra tutor web app](http://tiltonsalgebra.com); I know it well.
* _Hyde:_ I _am_ seeing issues, such as drawers that do not mask underlying widgets or (in the case of the bottom drawer) are always open. Might be me because..
* _Jekyll:_ Issues aside, Qxia seems OK on the preview app we will be seeing shortly
* _Hyde:_ I am just hacking and slashing at Qxia to give Cells a stage on which to show its stuff, and will look at wrapping ReactJs or extending an existing Clojure+ReactJS solution to see if Cells is better off extending one of those. But Qxia will get its own Git repo/Clojar and further development if my public demands it
* _Jekyll:_ I think I can get you programming your cell phone in fifteen minutes (if you have Cordova already installed). The headline says five but you are developer, you know how it goes
* _Hyde:_ I have only done Cordova+Android. PhoneGap did not roll over for me where Cordova did. iOS is up next on my do list. [Update: piece of cake: PhoneGap+iOS+Qxia now running on my iPad.]

OK, let us begin. I expect to be bashing away at the code and breaking things steadily, so the plan is to tag commits as I go and then reference them in prominent headers. You can check them out as you go if you get lost trying to follow my instructions.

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
git checkout qxiapreview
````
### Tag qxiapreview -- A qx.Mobile widget for your browser
We will walk through actually building an app for your mobile device shortly, but let us get the big picture first.

Please now open the file named below in your browser (I have tested Chrome and FireFox on Ubuntu), adjusting the path to match where you cloned the repo. Or do what I do: navigate to the index.html in my file browser and open it from there.
````
file:///home/kenneth/temp/rube/resources/identica/build/index.html
````
With luck we are now both looking at...

![Hello Mobile landing page](https://github.com/kennytilton/rube/blob/master/resources/identica/source/resource/identica/mmedia/hello-mobile-lander.png)

If not, I forgot to say...
> Please let me know of _any_ problems following this tutorial.

Speaking of problems, this is a long shot but if you have Cordova installed and have worked through their ["Creating your first app"](http://cordova.apache.org/docs/en/latest/guide/cli/index.html) successfully _on Android_, the instructions below will let you play with the app on your Android device (I have tested with a phone and tablet each a few years old).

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

You can also try the emulator, though that is so much harder that in practice I just use my device. The sequence I follow is, again starting from the `rube` directory at a bash prompt:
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

And right away we see (as promised) a glitch: the carousel panels are a whisker more narrow than the carousel thinks. On the first panel I see a dozen pixels of the second along the right edge. When I swipe left (mouse or finger) to the second panel, that same region is clipped on the left. I burned thirty minutes trying to make this go away then just tossed it into [PivotalTracker](https://www.pivotaltracker.com/story/show/121597957) (another good place for bug reports).

Also, if you tap the face, you will see double-drawing of the face, one offset vertically and partially masked. Momma don't let your babies grow up to be programmers.
#### A look under the hood
[Note that we are still on tag `qxiapreview`.]

If you have poked around a bit you have seem some terribly unsurprising connected behavior where one action effects something else. The main effort to date has been making peace with qx.Mobile in re all the things a good UI programmer needs to do, such as initializing a radio group to have other than the default (first) item selected when the user gets to the group, in turn so the Qxia programmer...may I digress?

> The spirit of all my many Cells Inside(tm) UI frameworks wrapping everything from Windows GDT to OpenGL to TCL/Tk and now qx.Mobile is to (a) make life vastly easier for the programmer (b) without getting between them and the wrapped library. (a) is achieved not just with the dataflow win, but also by hiding boilerplate and solutions to library quirks behind the Qxia API. (b) is achieved by otherwise exposing library features such that the library documentation also documents the wrapper: qx.Mobile classes and slots map isomorphically to Qxia types and keys. Anyway, the trivial behavior you see implemented in this widget demo tool does not reflect the work that has gone into solving for the developer the problems we face when trying to give the user a truly friendly experience. That said, qx.Mobile is a big library so much more such work will be needed if we decide to get serious about Qxia.

Now for that look under the hood.
#### The face that launched a thousand clicks
If you followed the hint on the landing page and clicked the face a few times, you saw several things follow from the resulting UI events:

1. The face drawing changed
1. The background color changed
1. The message above the face changed in style and content

Let us look at the code to see how that worked. But first, here are some notes to help you make sense of that code:
* `me` is a shorter version of `this` or `self` and works the same
* `(qxme X)` returns the qx.Mobile JS object wrapped by the Qxia model X
* `:par` is short for parent so, yes, children know their parent. Singular intentional. Whassat, a DAG? Watch out, btw, for a `(mypa)` macro soon expanding to `(:par @me)`, though more often these days I navigate to related widgets via `fget` ("family get") and its kin, functions that search the DAG for other models by name or type and eventually I am sure by an arbitrary matching function.
* `c-in` is a function that creates an input cell to be associated with a property of a `model`, which itself is pretty much just a map in an atom. Input cells are ones that can be set by procedural code, and are how we get data into our models. (It cannot be formulas all the way down.)
* `c?` produces a formula cell, one that calculates its first result when a model gets instantiated and then recalculates its value when any cell read during the most recent invocation changes
* `group` is a macro that expands to `(qx-make ::qxty/m.Group ..etc..)` where "etc" includes the boilerplate for  gathering the following forms as children (`:kids`) of the group
* keywords `css-class`, `mood`, `drawing`, and `listeners` are Qxia-specific. Other properties map to qooxdoo properties
* `(md-get <model> <slot>)` is the property reader of a model which cooperates with the Cells plumbing to (a) establish dependency and (b) if needed compute the slot JIT. Look for that syntax soon to be reduced to `(mgt <slot> <model>)` or, better, `(mood me)` expanding to `(md-get @me :mood)`, but for now I do not want to hide too much and making the code opaque.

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
As the notes suggested, the above form returns an atom (a) containing a map and (b) with `meta` where `::qxty/m.Group` is the `:type`. Let us call such beasts "models of type m.Group" or just "m.Groups". Code not shown will add this model as the child of some larger model, leading eventually up to a page (`m.NavigationPage`) and then our app (`Mobile`).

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
We need not dwell now on those details, but the astute reader is already contemplating how nifty the above code would look with similar `html` and `canvas` macros hiding the boilerplate. 

Back to the fun stuff, the dataflow.

The only input to this simple model/spreadsheet is the mood of the group which starts out as `:whatever`:
````
    (group [:showBorder true
            :mood (c-in :whatever)] 
      ..etc..
````
Recall that `c-in` creates a so-called "input" cell akin to actual spreadsheet software where one plays "what if?" with different values such as the prime rate to see how the rest of the spreadsheet model plays out. Spreadsheets get these inputs from a user typing in formula-less cells. With Cells Inside(tm) UI frameworks, things work about the same:
````javascript
      (qx-make ::qxty/m.Canvas
        ....
        :listeners {"click"
                    (fn [e me]
                      (md-reset! (:par @me) :mood
                        (case (md-get (:par @me) :mood)
                          :sad :happy
                          :happy :whatever
                          :whatever :sad)))})
````
OK, the user here is not exactly _deciding_ the input, but they are triggering it with mouse clicks translated by good old procedural code into state change. 

So why is the starting background green?
````javascript
      (qx-make ::qxty/m.Canvas
        ...
        :css-class (c? (case (md-get (:par @me) :mood)
                         :sad "cool"
                         :happy "hot"
                         :whatever "mild"))
````
The formula for `css-class` runs, settles on a new value ("mild" at first given the starting value of `:mood`) and over in our cleverly named `style.css` in `rube/resources/identica/source/css/` we have:
````css
.mild {
  background-color: forestgreen;
}
````
Simple, right? Okay, no: how did recalculating a property actually change the css applied to our canvas? Enter observers, via the `observe` multi-method specialized on the model property name and model type:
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
What a lot of code to add/remove lost/gained classes when something's `:css-class` changes. But it is done and we can forget it and just declaratively compute our CSS classes. [And I would love to see how a Clojurian would reduce that to like three lines. Or we could extend qooxdoo with a `setCssClasses`.]

> Oops. I forgot to explain `with-integrity`. That is rather hairy, so let me address that below rather than lose our flow. For now suffice to say some delicate choreography (handled by Qxia) is needed to drive a complex procedural framework from a non-deterministic* library such as Cells.

> * Non-deterministic?! Well, we just code our rules without thinking about the order in which we consult other cells. State change later propagates though the dependency graph highly determined** by the order we did not think about, and do not want to think about lest the declarative thing collapse in a heap.

> ** This is good for making bugs reproducible.

> I am also not bothering here with the JS interop such as `clj->js` and `(.addCssClasses ...etc)` (but Qxia has a bunch of such interop for those looking for working examples).

The second consequence of each face click was that the text above the canvas changed in content and style:
````javascript
      (qx-make ::qxty/m.Html
        :css-class "face-label"
        :html (c? (let [m (md-get (:par @me) :mood)]
                    (case m
                      :happy "<h1>Hi mom!</>"
                      :sad "<i>Uh-oh</>"
                      "<h3>hmmmm...</>"))))
````
The face-label CSS just keeps the html widget height fixed so things do not bounce around as the html changes and assumes different natural heights:
````css
.face-label {
  min-height : 50px;
}
````
Well this is getting boring. Let us digress a bit to address an important concern.
### I do declare!
Right, the declarative thing. Incredibly important, expressive, reliable, and transparent. Why is that damn thing green? Look at the rule. Now you know. ReactJS does this by diffing a DOM DSL, Cells does it by always knowing exactly what changed and hitting just those observers. And it ain't just properties of models.

This simple example does not require it, but elsewhere we have the model population itself, the DAG, changing as new inputs propagate through the dependency graph. If you manage to hack the login on the landing page you will arrive at a page with dynamic DOM:
````javascript
      (hbox [:name :stuff
             :translateY 72
             :css-class ["notsobig"]]
          (if (md-get (fget :greeter me) :greet?)
            (label "<h1>hello, world</>"
              :css-class "cool"
              :translateX 200
              :translateY 100)
            (image "identica/mmedia/earth-from-moon.jpg")))
````
Translation: as the `:greet?` property of the widget named `:greeter` toggles between `true` and `false`, the DOM under the `hbox` (horizontally laid out box of widgets) named `:stuff` changes and an observer (on the so-called `:kids` slot hidden here by the `hbox` macro) takes care of adding and removing the qx.Mobile widgets from the `hbox` container. Whew!

I have not gotten this far with the Clojure version, but over in the Common Lisp version I have a class called `family-values` that has an intermediate Cell for `kid-values` and a generic rule that efficiently computes gained/lost `:kids` so if just one comes/goes the rest need not be re-generated.

So, yeah, declarative and efficient, not by diffing, but by knowing what changed all the way up and down. End of digression...ok, one more thing.
#### I do _not_ declare!
Nowadays the idea of dataflow/reactive is downright ubiquitous. We have already mentioned Hoplon/Javelin, and shucks, qooxdoo itself has a so-called "data binding" mechanism. Thirty years ago the Common Lisp GUI framework Garnet included KR, a library very much akin to Cells. But not all dataflow libraries are born equal.

Many require the developer to write subscribe/notify code to achieve dataflow. Such code is quite simple, but it is "manual" in the sense that I have to stop and think about which other data I am using and wire up the dependencies. qooxdoo's data-binding falls into this category, along with many others. Cells and Javelin require only that the developer use their readers and setters while coding, then maintain the dependency graph themselves.

Ok, back to our example.
#### The Face
The last concern is how the face changes. This introduces just one more nuance:
````javascript
      (qx-make ::qxty/m.Canvas
        ...
        :drawing (c? (mood-face me)) )
````
Beezelbub! That does not reference any other Cell -- how is it producing different faces as the mood changes?! We better look at `mood-face`:
````javascript
(defn mood-face [me]
  (let [mood (md-get (:par @me) :mood)]
    (fn [me]
      (let [ctx (.getContext2d (qxme me))]
        (.clearRect ctx 0 0 300 300)

        (aset ctx "strokeStyle"
          (case mood
            :happy "#FF0"
            :sad "#F00"
            :whatever "#000"))

        (aset ctx "lineWidth" 3)

        (.beginPath ctx)
        (.arc ctx 75 85 50 0 (* 2 Math.PI)  true)
        (case mood
          :sad (do
                 (.moveTo ctx 60 110)
                 (.arc ctx 75 110 15 Math.PI 0 false))
          :whatever (do
                      (.moveTo ctx 55 110)
                      (.lineTo ctx 95 110))
          :happy (do
                   (.moveTo ctx 110 85)
                   (.arc ctx 75 85 35 0 Math.PI false)))

        (.moveTo ctx 65 75)
        (.arc ctx 60 75 5 0 (* 2 Math.PI) true)
        (.moveTo ctx 95 75)
        (.arc ctx 90 75 5 0 (* 2 Math.PI) true)
        (.stroke ctx)))))
````
Now you know why it is in its own function. 

So why are we getting different faces as the mood changes? We have to look closely, but two lines in we see:
````javascript
(defn mood-face [me]
  (let [mood (md-get (:par @me) :mood)]
    ...))
````
As promised, dependencies are established dynamically -- not lexically -- by reading another Cell using the `c-get` or `md-get` API functions.

The astute reader will note that we could just as easily have coded:
````javascript
      (qx-make ::qxty/m.Canvas
        ...
        :drawing (c? (mood-face me (md-get (:par @me) :mood))))
````
... but that is beside the point, and this use case arose naturally when I decided to break out all the drawing code into its own function and just happened to break out the Cell read along with the rest of the code, so the nice thing is that I did not have to burn brain cycles on preserving the dependency when refactoring.

I am sure this is getting tedious, but how did the face actually get redrawn? You guessed it. An observer on the `:drawing` slot:
````javascript
(defmethod observe [:drawing ::qxty/m.Canvas]
  [_ me new-fn _ _]
  (when new-fn
    (with-integrity [:client [:2-post-make-qx me]]
      (new-fn me))))
````
Too easy? But there is that `with-integrity` pixie dust again. What gives?

First, "integrity" is a callback (in the standup comedy sense) to what I called "data integrity" in [the Cells Manifesto](http://smuglispweeny.blogspot.com/2008/02/cells-manifesto.html), which I reprise here:

#### Data Integrity
When conventional application code assigns a new value to some input cell X, the Cells engine guarantees:
* recomputation exactly once of exactky that state affected by the change to X, directly or indirectly through some intermediate cell. Note that if A depends on B, and B depends on X, when B gets recalculated it may come up with the same value as before. In this case A is not considered to have been "affected" by the change to X and will not be recomputed.
* recomputations, when they read other cells, will see only values which are current with the new value of X. Example: if A depends on B and X, and B depends on X, when X changes A will be recomputed only once and will see a value for B already recomputed from the new value of X.
* similarly, observers must see only values current with the new value of X; and
* a corollary: should an observer change a cell Y, all the above must happen with values current not just with X but also with the value of Y _prior to the change to Y_.
* observer code must see only values current with X and not any values current with some _subsequent_ change to Y made by an observer

Now back to `(with-integrity [:client [:2-post-make-qx ...etc]`. Data integrity is achieved by processing various internal Cell steps in discrete queues dedicated to different types of activities. When wrapping things like Tcl/Tk and qooxdoo, we had to create a so-called "client queue" in the Cells engine to give the larger application a way to impose order on the otherwise non-deterministic state change cascading from new inputs, including possible sub-queues for the client activities. Without going into too much detail, `(with-integrity [:client [:2-post-make-qx ...etc]` translates to this direction to the Cells engine:

> After you have propagated a change through the model and observed all the Cell changes and now are processing these actions aimed at the client frame work, take care of this bad boy in the third phase dedicated to actions that must run after qooxdoo widgets have been instantiated and spliced into the runtime widget hierarchy.

The good news is that the Qxia user should not have to worry about this stuff until they have reached the black belt stage and want to.
### Yikes!
Well, that was a bit more than I intended at the outset. But I have been through dozens of tutorials over the past couple of months and they all remind me of [Heathkits](https://shop.heathkit.com/shop) I built as a child: I followed the wiring instructions and ended up with something wonderful but learned nothing because I was just following instructions like a [Chinese room](https://en.wikipedia.org/wiki/Chinese_room).

Hopefully with the above grounding the next exercise will be more fruitful.

Ready to [build a mobile app from scratch](https://github.com/kennytilton/rube/wiki/Intro-2:-Your-first-Qxia-mobile-app,-from-scratch) with ClojureScript and Qxia?



