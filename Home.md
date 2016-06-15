# Rube
######(and for now, Qxia)
A pure dataflow aka FRP aka reactive library for building application models that run by themselves, on Clojure or Clojurescript thanks. 

#### The Name
It seems no longer to be the case, but at one time the rules for the annual Rube Goldberg contest (https://www.rubegoldberg.com/contests/) included one beautifully written rule I will try not to butcher:

````
Once set in motion by the operator, a machine must run by itself
to task completion without further intervention.
````
ie, We laugh at Rube Goldberg Machines...

![automatic back scratcher](https://github.com/kennytilton/rube/blob/master/resources/identica/source/resource/identica/mmedia/rube_back11.gif) 

...but when it comes to running autonomously they have our software models beat: we have to write the code that moves our application models forward, something tedious and error-prone and of which we are unaware because it is the only paradigm for model building we know.

Qxia applies Rube (ne Cells) abstract modelling to the qooxdoo mobile JS library so we can build mobile apps with the support of the expressiveness and simplicity of the dataflow model.

If like me you hate reading you might want to continue with [the Qxia/Cells preview](https://github.com/kennytilton/rube/wiki/Program-your-phone-in-five-minutes) in which we see how Cells programming works in the context of programming your phone.

If you are curious about how Cells differs from "lifting" FRP such as [FrTime](http://docs.racket-lang.org/frtime/) and (closer to home) [Hoplon/Javelin](https://github.com/hoplon/javelin), here are a few differences I think I have right after some testing:

1. In Cells, if I have a rule that calls a conventional function and that function reads another Cell using the standard reader `c-get` provide by the Cells API, a dependency is established. The Javelin reader cannot be called lexically outside a formula, so any dependency desired must be referenced lexically in the formula itself.
1. If the formula for X is `(if A B C)` where each capital letter represents a Cell, and A is true, then the rule will not fire if C changes. If A goes to false, the rule will fire and then not fire should B change. Javelin establishes dependencies on any other cell lexically referenced.

This is not to say Javelin is not a mad cool library. #2 above probably does not matter for simple GUI rules and  #1 above was true of Cells for ages (and not much of a problem) until some wise Lisper opened my eyes to the magic of Common Lisp special variables (Clojure [dynamic vars](https://clojuredocs.org/clojure.core/binding)).

If you are wondering how Qxia/Cells differs from ReactJS, Cells covers the model as well as the view. This entire [Algebra site](http://tiltonsalgebra.com) including the expert math engine is one big spreadsheet. In fact, with a few hundred lines of glue Cells can even connect the application with the database. Search [here](http://smuglispweeny.blogspot.com/2008/03/my-biggest-lisp-project.html) for "metaclass".

I want to get on with [the Qxia/Cells preview](https://github.com/kennytilton/rube/wiki/Program-your-phone-in-five-minutes) so will end here with some other resources for those interested.

#### Some resources
The original write-up, the Cells Manifesto: http://smuglispweeny.blogspot.com/2008/02/cells-manifesto.html

The first Clojure version, with a hefty tutorial read-me: https://github.com/kennytilton/its-alive That is highly recommended for those interested in an in-depth look at Cells.

The first Clojurescript version: https://github.com/kennytilton/modeller -- a hot mess but with Figwheel and a Web sample via Sablono. A tip of the hat to Bruce Haumann for the "Hello Seymore" lein-figwheel quick start I worked from: https://github.com/bhauman/lein-figwheel/wiki/Quick-Start

Another tip of the hat to Andrew Vida for a huge leg up on testing via PhantomJS: http://blog.testdouble.com/posts/2015-10-12-configure-leiningen-for-clojurescript-and-clojure-testing.html

And I guess a double tip of the hat to the makers of Clojurescript for achieving so much portability. 
