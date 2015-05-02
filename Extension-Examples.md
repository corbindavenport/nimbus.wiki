These are various examples of Nimbus extensions. You can test out an example by entering the URL into the Extension Manager (found in Nimbus settings).

### Change color of tab bar to gray

This example uses the [JQuery CSS API](http://api.jquery.com/css/) to change the color of the Nimbus tab bar to gray.

```
// Extension information

var extension = {
  name: "Grayed out",
  description: "This changes the color of the tab bar to gray.",
  version: "1.0"
};

// Main function

function main() {
  $("#tabs").css("background", "gray", 'important');
  $(".tabs").css("background", "gray", 'important');
  $(".tab a").css("background", "gray", 'important');
  Materialize.toast('Grayed out!', 3000, 'rounded');
}
```
Try it out:
```
https://rawgit.com/corbindavenport/eae4309b7034ca09ef71/raw/62e6a01ca39e30bc984b938a23aa8113d161769c/grayedout.js
```

### Insert a picture

This example uses the [JQuery Prepend API](http://api.jquery.com/prepend/) and [Materialize media styles](http://materializecss.com/media-css.html) to insert an automatically-sized picture (inside a card) in top of the main tab.

Notice how the code is executed inside the `$(window).load` function. This means the code is executed after Nimbus is completely done loading.

```
// Extension information

var extension = {
  name: "Picture",
  description: "This adds a picture to Nimbus",
  version: "1.0"
};

// Main function

function main() {
  $(window).load(function(){
    $("#current").prepend('<div class="card"><img class="responsive-img" src="http://i.imgur.com/5LHPAuk.jpg"></div>');
  });
}
```
Try it out:
```
https://rawgit.com/corbindavenport/326c6a08b1c12dc8ad37/raw/8bc60b6cf6cf57a0c610960bed95fa125b05103a/picture.js
```

### Add a setting item

This example uses the [JQuery append API](http://api.jquery.com/append/) to insert a list item in the Nimbus settings. This would be useful if your extension requires it's own settings.

```
// Extension information

var extension = {
  name: "Setting",
  description: "This adds a setting item to the bottom of the Nimbus settings.",
  version: "1.0"
};

// Main function

function main() {
  $("#settings > .settings").append('<li class="settings-item">Sample setting item</li>');
}
```
Try it out:
```
https://rawgit.com/corbindavenport/d0c581ae8f3714414424/raw/ee04d4cd6cffdbbb2512788aed573859098e1980/setting.js
```