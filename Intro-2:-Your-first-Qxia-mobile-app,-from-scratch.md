
If you are coming from the [previous exercise](https://github.com/kennytilton/rube/wiki/Intro-1:----Program-your-phone-in-five-minutes) ...uh, the tag thing did not work out. Let's start over.

>Our objective: Over the next two sessions, to recreate the qooxdoo mobile login screen example in pure ClojureScript. This first session is dedicated to the "hello, world" of seeing _our_ CLJS running on our mobile device atop the qooxdoo JS library and Cells. The next session will flesh out the actual login example.

In qooxdoo one builds applications by defining custom classes. (They have their own nifty OOP hack.) We instead will write ClojureScript that dynamically assembles standard qooxdoo widgets*, assisted by Qxia.

> * Spoiler alert: the prototype model of Javascript makes object reuse a lot easier (need a special property/slot for a standard widget? Just add it.), but Cells goes even further by letting us specify property/slot-specific formulas, observers, and even `changed?` tests _per instance_.
 
Qxia is a qooxdoo wrapper masking that excellent library's quirks and procedural orientation, as well as leveraging the expressiveness of the ClojureScript version of Cells. It has now been spun off into its own [Qxia repository](https://github.com/kennytilton/qxia) where development and documentation will continue, but the time-frozen primordial version of the `tiltontec.qxia.*` source will live on here until the introductory demo/doc has been moved to the Qxia repo.

> Pro tip: we will be bouncing around between three projects, Cordova, qooxdoo, and our CLJS app. I have terminals dedicated to each, all under Ubuntu `byobu` with mnemonic screen names (`control-a comma`) "mylogin" (or "cordova"), "qxlogin", and "lein" (and others).

Let us begin by cloning the Rube repository anywhere you like:
````bash
git clone https://github.com/kennytilton/rube.git
````
From now on, where you see a path beginning `rube/...`, please understand that to mean `/path/to/where/you/cloned/rube`.
#### A qx.Mobile widget for your browser
Our first steps are incredibly easy. For me. We need to empower you in [qooxdoo mobile](http://manual.qooxdoo.org/5.0.1/pages/mobile/getting_started.html) and (optionally) [Cordova](https://cordova.apache.org/docs/en/latest/guide/cli/index.html) or PhoneGap by having you follow those links and work through their excellent starter tutorials. 

qooxdoo's is child's play if you already have Python installed and in your path. Cordova's almost killed me, but I am no Linux tooling fan.  It is optional because one tests in a browser during development.

###Update!
I just dug out my MacBook and PhoneGap there went smoothly right thru running on my iPad, perhaps because I used their IDE.

Now please execute the shell commands below.
````bash
cd rube
cordova create mylogin com.tiltontec.mylogin MyLogin
cd mylogin
cordova platform add android
cordova build
````
Give it a test if you like by attaching your android device to your computer with a USB cable and then:
```` bash
cordova run android
````
You should see the cute Apache Cordova image.

Now let us create the starter qooxdoo project we will soon transmogrify into our own application, siwtching to the name `qxlogin` (read "login in the qooxdoo project"):
````bash
cd rube/resources
create-application.py --type=mobile --name=qxlogin
cd qxlogin
./generate.py source
````
...and see that working by opening `rube/resources/qxlogin/source/index.html` in your browser.

Onward Clojurians!
#### Cordova, meet qooxdoo. qooxdoo, this is Cordova.
Now let's connect the two starter projects, guided somewhat by the [qx.Mobile guidance here](http://manual.qooxdoo.org/5.0.1/pages/mobile/deployment.html#configure-cordova-for-deploying-your-qx-mobile-application) but fixing the documentation bug suggesting qooxdoo material should be copied into `assets/www`. (`assets/www` actually gets populated (hence overwritten) by the `cordova build` command.)

Step one is to have qooxdoo generate a "build" version pulling everything together and minifying it (and, by the way, losing some sanity checks valuable during development). Pretty simple, bless qooxdoo:
````bash
cd rube/resources/qxlogin
./generate.py build
````
 and then copy it to the Cordova world:
````bash
cd rube/mylogin/www
rm index.html
rsync -r ../../resources/qxlogin/build/* .
````
> If we are going to continue with Qxia we should figure out how to automate the above with the [qooxdoo generator](http://manual.qooxdoo.org/5.1/pages/tool/generator/generator.html). It looks like we could automate the rsync as well as the following steps, and even use its `watch` capability to do so as we work. Or we could just make it a separate `job`, include `cordova run android`, and have, say, `./generate.py cordova` bringing our app on our table in one go.

OK, the mylogin Cordova project now has the qxlogin app, but we trashed the Cordova index.html along the way so we have to recover a bit of it.

Edit `rube/loginclj/www/index.html` and add this script tag to the `<head>` section:
````html
<script type="text/javascript" charset="utf-8" src="cordova.js"></script>
````
> Caveat: the qooxdoo deployment doc worries about matching the `src` attribute above with the actual `cordova<version>.js` generated by Cordova, but that may be obsolete advice: when I generate Cordova projects now the reference is to plain `cordova.js` as shown above.

My whole file now looks like this:
````html
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8" />
  <title>qxlogin</title>

  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=0, minimum-scale=1.0, maximum-scale=1.0" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="default" />
  <meta name="format-detection" content="telephone=no" />
  <meta name="msapplication-tap-highlight" content="no"/>
  <script type="text/javascript" charset="utf-8" src="cordova.js"></script>
  <script type="text/javascript" src="script/qxlogin.js"></script>
</head>
<body>
</body>
</html>
````
Now we are ready to go:
````bash
cordova build
cordova run android
````
If all goes well you should now see the qx.Mobile starter app featuring a not too rigorous login on your Android device.

Yowza! We are getting warm.

#### And now the star of our show...
Now we go for the gold, connecting a ClojureScript project to our mobile app. We rip out the starter app (losing the code below and its references to classes defined in the `pages` sub-directory) and replace it with a one line hook into our as yet unbuilt CLJS app.

Please open this file in the editor of your choice:
````
rube/resources/qxlogin/source/class/qxlogin/Application.js
````
..and scroll down to the last page to find this code:
````javascript
      var login = new h.page.Login();
      var overview = new hellologin.page.Overview();

      // Add the pages to the page manager.
      var manager = new qx.ui.mobile.page.Manager(false);
      manager.addDetail([
        login,
        overview
      ]);

      // Initialize the application routing
      this.getRouting().onGet("/", this._show, login);
      this.getRouting().onGet("/overview", this._show, overview);
````
Delete that code (or comment it out to make falling back for sanity checks easier) and replace it with this code. btw, this temporarily breaks our app, so do not try building/testing for a while:
````javascript
      qx.ui.mobile.page.Manager;
      qx.ui.mobile.page.NavigationPage;
      loginclj.core.loginclj(this, this._show);
````
[Yeah, if we made the `show` function public we could just pass in `this` the app, but I usually do not get fancy like that this early on.]

What is up with the first two lines above? 

1. qooxdoo's `generate.py` (source or build) decides which classes to include in its output by examining our static source. 
1. We dynamic language folk do not play static source.
1. So we will reference classes on the fly and not find them.
1. Because `generate.py` did not see us using them in static source. 
1. Explaining the first two lines (in static source Application.js) which make clear to generate.py our intentions.
1. QED

> For fun, after things are working, comment those lines out and re-generate.py so you get used to the resulting error (which will likely be highly inscrutable and about `null`). It will come up when on a rare occasion you decide to use a new qooxdoo class and forget to add a mention thereof to Application.js.
> ps. My working code lists dozens of classes in my Application.js. The configuration of qooxdoo's generator offers [promising options](http://qooxdoo.readthedocs.io/en/latest/pages/tool/generator/generator_config_articles.html) in re avoiding that, but I have not been able to make any of them work more simply than just listing classes in Application.js as we decide to use them.

Let us confirm that we have broken things:
````bash
cd rube/resources/qxlogin
./generate.py source
````
We should see approximately:
````bash
Warning: qxlogin.Application (66): Unknown global symbol used: loginclj.core.loginclj
````
No surprise -- we have not yet written that. But guess what? Even after we do we will still get that warning. The warning is benign, but who likes warnings?

Please edit `Application.js` again and add a line to the declarations just above the application class definition so it looks like this:
````javascript
/**
 * This is the main application class of your custom application "qxlogin"
 *
 * @asset(qxlogin/*)
 * @ignore(loginclj.core.loginclj)
 */
````
Now it is almost time to write some ClojureScript (the function `loginclj`), but first let us deal with another consequence of our devotion to dynamic programming.
#### (apply new ...?!)
qooxdoo can get a little quirky with its class constructors. Specifically, sometimes we _must_ provide initialization values as parameters to the constructor, though usually we can just `set` them right after construction in a pile of JSON. But we want Qxia to handle widget construction from a minimum of information so we can code quickly. Ideally, we should be able to provide a Qxia type (translating unambiguously to a qooxdoo class), list zero or more args for the constructor, and let Qxia handle the rest. 

ie, We want to be able to code `(apply new <class> <constructor-arg-list>)`. Let us set that up.

Please add this script tag to the `<head>` of `rube/resources/qxlogin/source/index.html`:
````html
  <script type="text/javascript">
    var MyTerop = {};
    MyTerop.make = function(cls) {
        return new (Function.prototype.bind.apply(cls, arguments));
    };
  </script>
````
Works great, but when we code calls to `MyTerop/make` we get benign but alarming CLJ compilation errors that make true errors hard to see. Hopefully someone smarter than I can figure out how to make those go away.

We are getting downright hot. Let us complete the loop with an absolute minimum of the qooxdoo login example as a significant baby step: seeing our CLJS running on a device.
#### 1. Write our CLJS code and compile to JS
First we generate the `.js`:
````bash
mkdir rube/src/loginclj
cd rube/src/loginclj
touch core.cljs
````
Please now open said core.cljs in the editor of your choice and populate it with something this:
````javascript
(ns loginclj.core
  (:require
   [tiltontec.model.core
    :refer-macros [c?kids]]
   [tiltontec.qxia.types :as qxty]
   [tiltontec.qxia.core
    :refer [label qx-make] ]
   [tiltontec.qxia.macros
    :refer-macros [navigation-page]]))

(defn ^:export loginclj [this shower]
  ;;
  ;; we will learn about all this in the
  ;; next phase where we really build out the login
  ;;
   (qx-make ::qxty/Mobile
     :qx-me this
     :pager (new js/qx.ui.mobile.page.Manager false)
     :shower shower
     :kids (c?kids
               (navigation-page ["Login" "/"][]
                 (label "<h1>Hi, Mom!</h>")))))
````
Now we arrange for `leiningen` to compile our code and output it over in the `qxlogin` directory where `./generate.py build`s will find it. Please add this job spec to project.clj, perhaps just above the :hellomobile job:
````javascript
   :loginclj {:source-paths ["src"]
               :compiler {:foreign-libs [{:file "resources/qxlogin/source/script/loginclj.js"
                                          :provides ["loginclj"]}]
                          :output-to "resources/qxlogin/source/script/loginclj.js"
                          :output-dir "resources/qxlogin/source/script/out"
                          :optimizations :whitespace}}
````
And with luck we can now compile the JS for the source test of our first app:
````bash
lein cljsbuild once loginclj
````
I apologize for the promised (benign) warning noise:
````bash
WARNING: No such namespace: MyTerop, could not locate MyTerop.cljs, MyTerop.cljc, or Closure namespace "" at line 105 src/tiltontec/qxia/base.cljs
WARNING: Use of undeclared Var MyTerop/make at line 105 src/tiltontec/qxia/base.cljs
WARNING: No such namespace: MyTerop, could not locate MyTerop.cljs, MyTerop.cljc, or Closure namespace "" at line 105 src/tiltontec/qxia/base.cljs
WARNING: Use of undeclared Var MyTerop/make at line 105 src/tiltontec/qxia/base.cljs
````
Make sure that our JS got generated in the right place:
````bash
cd rube/resources/qxlogin
ls source/script/loginclj.js
````
####2. Tell our qooxdoo project to load our CLJS->JS code
Modify source/index.html to load our CLJS-originated code by adding this to the `<head>` of index.html:
````html
  <script type="text/javascript" src="script/loginclj.js"></script>
````
...and now build our qooxdoo _source_ variant of the app:
````bash
.\generate.py source
````
Open index.html in your browser, and confirm that we have _almost_ programmed mobile from CLJS.
#### Mobile CLJS Rizing
It is just "Hi, Mom!" and just a so-called development "source" build by qooxdoo, but we wrote it in ClojureScript and can see it in a browser. And once I get this far it I never have a problem completing the journey and running my project on my Android device. 

We are on final approach.

The first thing we need is a release build by the qooxdoo generator, which rolls everything up into a single `loginclj.js` file. (The `source` build actually uses relative paths to reference files in the qooxdoo installation directory). 

We start by creating a dedicated `lein` job for that. Please edit project.clj and add this "build" job under the `loginclj` source/development job:
````javascript
:logincljbuild {:source-paths ["src"]
          :compiler {:foreign-libs [{:file "resources/qxlogin/source/script/loginclj.js"
                                     :provides ["loginclj"]}]
                     :output-to "resources/qxlogin/build/script/loginclj.js"
                     :output-dir "resources/qxlogin/build/script/out"
                     :optimizations :whitespace}}
````
That does nothing different other than write the same JS over in our qooxdoo project's "build" directory. So let us get that done:
````bash
lein cljsbuild logincljbuild once
cd rube/resources/qxlogin
./generate.py build
````
You can test that by opening in your browser:
````bash
rube/resources/qxlogin/build/index.html
````
Now again we move our qooxdoo project beef into the land of the Cordova project:
````bash
cd rube/mylogin/www
rsync -r ../../resources/qxlogin/build/* .
````
...which again trashed our index.html, so again we have to restore the script tag that pulls in Cordova. Please add this tag to the `<head>` of `rube/mylogin/www/index.html`:
````html
<script type="text/javascript" charset="utf-8" src="cordova.js"></script>
````
The good news is that in practice we rarely need to alter the index.html, so in the future we can selectively rsync just the resource and script subdirectories. I guess we can also script that tag back in automatically. Left as an exercise.
 
Start icing the champagne...
````bash
cordova build
cordova run android
````
If you know your K&R, getting to "hello, world" is specifically about the surprising amount of tooling we must sort through before actually getting on with coding. The qx.Mobile starter app does quite a bit more than say "Hi, Mom!", but the tooling is behind us. 

In our next installment we will replicate that faithfully. Let's get on with [some qx.Mobile coding](https://github.com/kennytilton/rube/wiki/Intro-3:-Replicating-the-qx.Mobile-starter-app-with-ClojureScript) in ClojureScript and Qxia.
