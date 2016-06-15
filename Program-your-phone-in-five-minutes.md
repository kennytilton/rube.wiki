We have two goals:

1. Get you programming your phone fairly easily.
1. Give you a feel for dataflow programming the Cells way.

Before diving in, some Jekyll & Hyde disclaimers to help you decide if you want to read further:

* _Jekyll:_ I have been coding exclusively in Common Lisp for over twenty years
* _Hyde:_ I have been coding Clojure for over two months; coding and style suggestions are extremely welcome
* _Jekyll:_ Common Lisp Cells is crazy mature and gets like one bug fix a year if that, and in creating Cells for Clojure I did a literal translation to inherit that reliability
* _Hyde:_ I did add some capabilities such as standalone Cells and Cell-specific observers and change detection so issues might arise
* _Jekyll:_ qooxdoo is terrific: clearly written, extensively featured, fast, and mature. The desktop version supports this extensive [expert Algebra tutor web app](http://tiltonsalgebra.com).
* _Hyde:_ I _am_ seeing issues, such as drawers that do not mask underlying widgets or (in the case of the bottom drawer) are always open. Might be me because..
* _Jekyll:_ Issues aside, Qxia seems OK on the preview app we will be seeing shortly
* _Hyde:_ I am just hacking and slashing at Qxia to give Cells a stage on which to show its stuff, and will look at wrapping ReactJs or extending an existing Clojure+ReactJS solution to see if Cells is better off extending one of those. But Qxia will get its own Git repo/Clojar and further development if my public demands it
* _Jekyll:_ I think I can get you programming your cell phone in fifteen minutes (if you have Cordova already installed). I said five but you are developer, you know how it goes
* _Hyde:_ I have only done Cordova+Android. PhoneGap did not roll over for me where Cordova did. iOS is up next on my do list.

OK, let us begin. I expect to be bashing away at the code and breaking things steadily, so the plan is to tag commits as I go and then reference them in prominent headers. Sadly, I see no way around `git pull origin master --tags` to get those (pulling alone has not worked for me, though I get all tags when I clone).

Let us see if that works:

#### Tag qxiapreview -- A widget showcase you can view in your browser
