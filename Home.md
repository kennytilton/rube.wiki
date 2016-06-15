# Welcome to the rube wiki!
...and for now, the Qxia wiki.

Qxia applies Rube (ne Cells) abstract modelling to the qooxdoo mobile JS library so we can build mobile apps with the support of the expressiveness and simplicity of the dataflow model.

If like me you hate reading you might want to continue with [the Qxia/Cells preview](https://github.com/kennytilton/rube/wiki/Program-your-phone-in-five-minutes) in which we see how Cells programming works in the context of programming your phone.

If you are curious about how Cells differs from "lifting" FRP such as [FrTime](http://docs.racket-lang.org/frtime/) and (closer to home) [Hoplon/Javelin](https://github.com/hoplon/javelin), here are a few differences I think I have right after some testing:

1. In Cells, if I have a rule that calls a conventional function and that function reads another Cell using the standard reader `c-get` provide by the Cells API, a dependency is established. The Javelin reader cannot be called lexically outside a formula, so any dependency desired must be referenced lexically in the formula itself.
1. If the formula for X is `(if A B C)` where each capital letter represents a Cell, and A is true, then the rule will not fire if C changes. If A goes to false, the rule will fire and then not fire should B change. Javelin establishes dependencies on any other cell lexically referenced.

This is not to say Javelin is not a mad cool library. #2 above probably does not matter for simple GUI rules and  #1 above was true of Cells for ages (and not much of a problem) until some wise Lisper opened my eyes to the magic of Common Lisp special variables (Clojure [dynamic vars](https://clojuredocs.org/clojure.core/binding).

If you are wondering how Qxia/Cells differs from ReactJS, Cells covers the model as well as the view. This entire [Algebra site](http://tiltonsalgebra.com) including the expert math engine is one big spreadsheet. In fact, with a few hundred lines of glue Cells can even connect the application with the database. Search [here](http://smuglispweeny.blogspot.com/2008/03/my-biggest-lisp-project.html) for "metaclass".
