Welcome to part III of this introduction to programming a mobile device with ClojureScript and Cells.

You need not have read [Part I](https://github.com/kennytilton/rube/wiki/Program-your-phone-in-five-minutes), but [Part II](https://github.com/kennytilton/rube/wiki/Your-first-Qxia-mobile-app,-from-scratch) is quite the prerequisite.

###Beyond "Hi, Mom!"
Now that we have "Hi, Mom!" running on your mobile device (or just in your browser if you are content with that), let us do our best to faithfully recreate the starter app created automatically by qooxdoo when we create a new mobile project thusly:
````bash
create-application.py --type=mobile --name=qxlogin
````
Again assuming the prerequisite Part II, let's take a look around in the qooxdoo version:
````bash
cd rube/resources/qxlogin/source/class/qxlogin
````
You may have elected to trash the starting point in Application.js, so here is that:
````javascript
      var login = new qxlogin.page.Login();
      var overview = new qxlogin.page.Overview();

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
You can view the definitions of the `login` and `overview` pages in, well, the `pages` subdirectory.
[more RSN]