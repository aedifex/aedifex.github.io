---
layout:     post
title:      "Animate Your Name"
date:       2019-02-07
author:     "Christopher Black"
thumbnail-img: /assets/img/animate-thumb.jpg
js:
  - "/assets/js/animate-your-name/alphabet.js"
  - "/assets/js/animate-your-name/bubbles.js"
---

<canvas id="myCanvas"></canvas>
<script>
  // The bubbles scripts load at the end of the page, so wait for them
  document.addEventListener("DOMContentLoaded", function () {
    var red = [0, 100, 63];
    var orange = [40, 100, 60];
    var green = [75, 100, 40];
    var blue = [196, 77, 55];
    var purple = [280, 50, 60];

    drawName("You are beautiful", [red, orange, green, blue, purple]);
    bubbleShape = "circle";
    bounceBubbles();
  });
</script>

This was a special project for me. I was getting back into programming and found the lesson "Animate Your Name" on Codecademy a few years back. It was a pretty gentle introduction to JavaScript but the end result was really spectacular, as you can see above.

I wanted to incorporate something similar here on my nascent blog. When I visited Codecademy to try to recreate the effect I couldn't find the lesson; looks like they've removed it from their site. A few Google searches later I realized how popular the lesson was; other people were looking for information on how to recreate the effect as well.

<https://stackoverflow.com/questions/25172693/javascript-how-to-recreate-animate-your-name-lesson-from-codecademy>
 
Eventually I was able to replicate the effect after a bit of trial and error. The HTML/JavaScript is very simple ~ it was really a matter of finding the correct external assets, i.e. (bubbles.js && alphabet.js).


From main.js
```
var displayText = "You are beautiful";

var red = [0, 100, 63];
var orange = [40, 100, 60];
var green = [75, 100, 40];
var blue = [196, 77, 55];
var purple = [280, 50, 60];
var letterColors = [red, orange, green, blue, purple];

drawName(displayText, letterColors);
bubbleShape = 'circle';
bounceBubbles();
```

Once I found the assets I did something crazy like copy the files locally, create a small repository and put it on [GitHub](https://github.com/aedifex/Animate-Your-Name) for posterity. The repo includes everything needed to recreate the effect. Enjoy!
