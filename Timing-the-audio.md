This code continues on from the last step where I explained the conditions for ```checkHasInteracted()``` to be executed. I will be touching on this code again briefly as a refresher.

Initially, when I started on this file, I had an [audio file sourced from YouTube](https://www.youtube.com/watch?v=69AyYUJUBTg). It sounded a little old-timey, because it is, but it gave me just the right amount of nostalgia and so I decided to download a little audio file from it. This I imported under its personal little folder, ```./assets/audio/tloz-audio.mp3```

Here is the code that executes ```checkHasInteracted()``` under the right conditions.

```js
// if you recall from the previous page, clientY is the variable that stores the Y position of the users cursor while dragging is taking place.
// if this value is smaller than 500 AND the user has not interacted (aka hasInteracted = false), execute the following code.. 
if (clientY < 500 && !hasInteracted) {
      // set hasInteracted to true
      hasInteracted = true;
      // add the class .master-sword-main-transition to the body. i will show this 
      keyframe animation under this javascript. it makes the page fade out to white over 
      the course of 10 seconds.
      bodyElement.classList.add("master-sword-main-transition");
      // set a timeout event for 8000ms/8s, and once this time has passed, execute 
      function switchScenes()
      setTimeout(switchScenes, 8000);
      // execute checkHasInteracted()
      checkHasInteracted();
    }
```

Here is the simple, small CSS for the animation.
```css
/* the animation on the specific class */
.master-sword-main-transition {
  animation: master-sword-transition-keyframes 10s forwards;
}

@keyframes master-sword-transition-keyframes {
  0% {
    opacity: 1;
  }

  100% {
    opacity: 0;
  }
}
```
Still following? Okay, great! Let's go, then.


***


Before I get to explaining ```checkHasInteracted()```, I have to explain why I resorted to a function for this to begin with. ```checkHasInteracted()``` is simply a function that stores the code that plays the audio, on the condition that ```hasInteracted``` is true. So initially, I simply had this written out: 

```js
// the same code as above
if (clientY < 500 && !hasInteracted) {
  hasInteracted = true;
  bodyElement.classList.add("master-sword-main-transition");
  setTimeout(switchScenes, 8000);
  // new code starts here
  function play() {
    let audio = new Audio("./assets/audio/tloz-audio.mp3");
    audio.play();
  }

  console.log("hasInteracted is true");
  play();
} else {
  console.log("hasInteracted is false");
}       
```

Now, the variable ```clientY``` lives inside a function inside a function. The direct parent function of the element was the function ```elementDrag(e)```. This is the function that allowed directly for the dragging of the Master Sword out of the pedestal on the page. This means that because this function executes while the element is being dragged, which it is meant to, ```clientY``` is being updated with every change in the cursor position. 

So you could only imagine what I was hearing.

Or, if you don't want to imagine, I've provided a link to the audio on YouTube. Be warned that it is [very loud.](https://youtu.be/6Strurx-CWg)


It was essentially executing the audio for _every update of the mouse position,_ which is happening constantly, with each pixel. So I had to find another way.

My first solution was the following:
```js
// same code as before
if (clientY < 500 && !hasInteracted) {
  hasInteracted = true;
  bodyElement.classList.add("master-sword-main-transition");
  setTimeout(switchScenes, 8000);

  // new code starts here
  if (hasInteracted) {
    function play() {
      let audio = new Audio("./assets/audio/tloz-audio.mp3");
      audio.play();
    }

    console.log("hasInteracted is true");
    play();
  } else {
    console.log("hasInteracted is false");
  }
}
```
But this did the exact same thing. Then, I separated them:
```js
    if (clientY < 500 && !hasInteracted) {
      hasInteracted = true;
      bodyElement.classList.add("master-sword-main-transition");
      setTimeout(switchScenes, 8000);
      checkHasInteracted();
    }

    
    if (hasInteracted === true) {
      function play() {
        var audio = new Audio("./assets/audio/tloz-audio.mp3");
        audio.play();
      }
      console.log("hasInteracted is true");
      play();
    } else {
      console.log("hasInteracted is false");
    }
   }
```
Once again, the same story, which I should have expected.

Eventually, what worked for me was passing a function: ```checkHasInteracted()```, which is just a function with the same exact code, which solved my problem.
```js
if (clientY < 500 && !hasInteracted) {
  hasInteracted = true;
  bodyElement.classList.add("master-sword-main-transition");
  setTimeout(switchScenes, 8000);
  checkHasInteracted();
}

function checkHasInteracted() {
  if (hasInteracted === true) {
    function play() {
      var audio = new Audio("./assets/audio/tloz-audio.mp3");
      audio.play();
    }
    console.log("hasInteracted is true");
    play();
  } else {
    console.log("hasInteracted is false");
  }
}
```
Now the audio plays only once, and does not explode my ears, your ears, or the users ears.

This code has remained the same, other than the fact that to avoid having to perfectly time the moment that the audio file starts playing (since it overlaps two pages - a buildup of the audio on the first page as it fades out, and the conclusion of the audio once the second page appears), I've split the audio up into just those two parts: ```./assets/audio/buildup-audio.mp3``` and ```./assets/audio/reveal.mp3```, and the latter of which will be played as soon as the second page is appended. I tried to seek an already existing function to make this work, and so I was able to expand on ```switchScenes()```

```js
function switchScenes() {
    bodyElement.replaceChild(itemPopup, masterSwordScene);
    bodyElement.classList.remove("master-sword-main-transition");

    function play() {
        let audio = new Audio("./assets/audio/reveal-audio.mp3");
        audio.play();
    }

    play();
}
```

```SIDE NOTE:``` for a long time I was thinking of writing a code that aborts the error that you must interact with the document or an audio will not play, which was a problem that was present for a long time: you could move the master sword and no sound would play. However, I eventually added a popup, so this was not necessary anymore, as this counts as an interaction so the error no longer shows.