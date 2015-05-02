### What is an extension?

Starting with Nimbus 2.0, developers can develop extensions for Nimbus that add functionality. Nimbus extensions are written in JavaScript (and JQuery), with full access to the Nimbus UI.

Even better, extensions can implement UI elements using the [Materialize](http://materializecss.com) framework.

### Extension structure

Nimbus extensions are JavaScript files, but a few elements are required to fully work with Nimbus. Here's an example:

```
// Extension information

var extension = {
	name: "Test Extension",
	description: "This is an example of an extension.",
	version: "1.0"
};

// Main function

function main() {
	Materialize.toast('Works!', 3000, 'rounded');
}
```

The first part declares information about the extension. This is used by Nimbus to display information about the extension in the settings. All variables are required (name, description, and version).

As you can see, there is a function called `main()`. This is the main function, and contains all the code required for the extension. All code should be placed in the main function. When Nimbus is loaded, it goes through the list of user-installed extensions and runs each extension's `main()` function one at a time. Therefore, you do not need to run the `main()` function within the extension script.

Inside the main function, a toast alert is shown with the contents 'Works!' for 3 seconds. Toast alerts, along with hundreds of elements that Nimbus and extensions can use, is part of the [Materialize](http://materializecss.com) framework.

### Installing extensions

Installing extensions inside Nimbus is relatively easy. Simply open Nimbus (2.0 or above), press the Settings button in the Current tab, press Manage Extensions, and press 'Install extension from URL'. Try installing the sample above by entering it's URL below in the text box:

```
https://rawgit.com/corbindavenport/2d561d1cea87b631e55e/raw/485b979b3a1a324af81480170607da76131fe5ed/sample.js
```

When you press add, Nimbus automatically adds it to the database of extensions and attempts to run the `main()` function. You should see the toast alert display 'Works!', indicating the script has been loaded and executed.

### Distributing extensions

When you create your own extensions, they have to be hosted on an webserver. They also have to be served with the MIME type `application/json`. One way to host extensions is to upload them to [GitHub Gist](https://gist.github.com) and generate a [RawGit](https://rawgit.com) URL.

If you want to make the URL look a little nicer, you can try using a URL shortner service like [Goo.gl](http://goo.gl). Be sure to test the shortened URL, because some link shorteners aren't compatible with Ajax (which Nimbus uses to download extension scripts).