I figured that I should get this part set up fast, since I didn't want to write HTML code and then write a code afterwards that appends the code, because I've done this before and had trouble with the, particularly JavaScript code, no longer manipulating the HTML as it should once it was dynamically loaded in.. despite everything appearing to be correct. So to prevent this and learn from my mistakes, I took this measure.

Also, dynamic page loading was a **must,** considering the fact that this project was meant to be a **one-pager** and my concept contains several pages. Oops.
 
First, I made an object of objects, with each key containing a page with the value being a template string full of HTML. Brace yourself: this is hard for me to look at too, considering it's no longer color-coded the way we're used to HTML being.
```js
const DYNAMIC_PAGES = {
  Pages: {
    "master-sword": `
      <main class="master-sword-main">
        <section class="zelda--wrap">
          <section class="zelda--dialog--wrap">
            <p class="zelda--name">
              Rose
            </p>
            <section class="zelda--dialog--inner">
              <p class="zelda--dialog--text">
                Traveler! Get to know <span class="zelda--highlight">me</span> by picking up the <span class="zelda--highlight">Master Sword</span>! Only you can do it..
              </p>
            </section>
            <section class="zelda--triangle"></section>
          </section>
        </section>

        <section id="master-sword-container">
          <section id="master-sword">
            <img src="./assets/images/sharp-mastersword.png" alt="Master Sword"/>
          </section>
        </section>

      </main>
    `,
    "item-popup": `
      <main class="item-popup-main">
        <section class="zelda--wrap">
          <section class="zelda--dialog--wrap">
            <section class="zelda--dialog--inner">
              <section id="deck-row">
                <img class="stacked-cards" src="./assets/images/stacked-cards.png" alt="Stacked deck of cards.">
              </section>
              <section id="deck-column">
                <h1>Deck of Cards</h1>
                <span></span>
                <p>The Master Sword's spirit revealed to you.. a deck of cards? What could these contain?</p>
              </section>
            </section>
            <section class="zelda--triangle"></section>
          </section>
        </section>
      </main>
    `,
    "cards-revealed": `
      <main class="cards-revealed-main">
        <h1 aria-label="Heading: View your cards!">View your cards!</h1>
        <section class="cards-container" role="list" aria-label="About me List">
          <section class="flip-card box" tabindex="0" aria-label="Flip Card">
            <section class="flip-card__front-side" aria-hidden="true">
              <img class="hyrule-crest" src="./assets/images/hyrule-crest-unedited-removebg-preview.png" alt="Hyrule Crest" aria-label="Image: Hyrule Crest"/>
            </section>
            <section class="flip-card__back-side"></section>
          </section>
          <section class="flip-card box" role="group" tabindex="0" aria-label="Flip Card">
            <section class="flip-card__front-side" aria-hidden="true">
              <img class="hyrule-crest" src="./assets/images/hyrule-crest-unedited-removebg-preview.png" alt="Hyrule Crest" aria-label="Image: Hyrule Crest"/>
            </section>
            <section class="flip-card__back-side"></section>
          </section>
          <section class="flip-card box" role="group" tabindex="0" aria-label="Flip Card">
            <section class="flip-card__front-side" aria-hidden="true">
              <img class="hyrule-crest" src="./assets/images/hyrule-crest-unedited-removebg-preview.png" alt="Hyrule Crest" aria-label="Image: Hyrule Crest"/>
            </section>
            <section class="flip-card__back-side"></section>
          </section>
        </section>
      </main>
    `,
  },
};

```

This in itself is nothing all too special. It's more so the actual 'functionality' to transition between these pages. It's not one set function, as each page has a different trigger.

Back to some nice, color-coded code.
```js
const masterSwordScene = new DOMParser().parseFromString(
  DYNAMIC_PAGES.Pages["master-sword"],
  "text/html"
).body.firstChild;

const cardsRevealedScene = new DOMParser().parseFromString(
  DYNAMIC_PAGES.Pages["cards-revealed"],
  "text/html"
).body.firstChild;

const itemPopup = new DOMParser().parseFromString(
  DYNAMIC_PAGES.Pages["item-popup"],
  "text/html"
).body.firstChild;

const bodyElement = document.getElementsByTagName("body")[0];
bodyElement.appendChild(masterSwordScene);
```

I intentionally choose to store the HTML and parse it using ```new DOMParser()``` in ```innerHTML```'s stead, as it allow me more control over the content before I decide to append it to the HTML, as opposed to the other method in which you would typically have to ensure everything is in order before appending it. This method allows me peace of mind and it's nice to have it all stored in a little variable I can call on from anywhere in the code. This is my first time using this, and I feel it's a method I will remember and hopefully optimize on even further going forwards.

Contrary to my earlier words, I did at first end up using innerHTML, out of pure force of habit.. Here's that code.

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
Simple as that.

In this section, what is really relevant for the dynamic page loading are the conditions stated and the function ```switchScenes()```. If you'd like to read more about the specifics and the devastating error I faced during the writing of the audio code, feel free to skip on ahead to the [audio section of this documentation.](https://github.com/rosemulazada/web-app-from-scratch-2324/wiki/Timing-the-audio)

Before I get to explaining ```checkHasInteracted()```, I have to explain why I resorted to a function for this to begin with. ```checkHasInteracted()``` is simply a function that stores the code that plays the audio, on the condition that ```hasInteracted``` is true. So initially, I simply had this written out: 

```js
// the same code as above
if (clientY < 500 && !hasInteracted) {
  hasInteracted = true;
  bodyElement.classList.add("master-sword-main-transition");
  setTimeout(switchScenes, 8000);
  // new code starts here
  function play() {
    let audio = new Audio("./assets/audio/buildup-audio.mp3");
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

Or, if you don't want to imagine, I've provided a link to the audio on YouTube. Be warned that it is [very loud.](youtube link)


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
      let audio = new Audio("./assets/audio/buildup-audio.mp3");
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
        var audio = new Audio("../docs/assets/audio/buildup-audio.mp3");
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
      var audio = new Audio("../docs/assets/audio/buildup-audio.mp3");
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

Here is the code for ```switchScenes()```
```js
function switchScenes() {
     bodyElement.innerHTML = DYNAMIC_DATA.Pages["cards-revealed"];
     bodyElement.classList.remove("master-sword-main-transition");
     function play() {
       var audio = new Audio("../docs/assets/audio/reveal-audio.mp3");
       audio.play();
     }
     play();
   }
```

Like I said, initially I used ```innerHTML```, but I found that there were much better methods of going about it. I found this to be annoying since I wanted to remove the contents of the previous page and append a new one, so I had to constantly first remove the previous elements and then set the ```innerHTML```. So I started seeking for a simpler way, and stumbled upon an article explaining this method of which I had never heard before: [```replaceChild(a,b)```](https://marian-caikovski.medium.com/modern-alternatives-to-innerhtml-and-appendchild-296b9e5a5d28). In this case, ```a``` represents the variable for the HTML to be appended, and ```b``` represents the variable for the HTML to be removed. This makes it much easier as the function handles both at once, but it also works perfectly with ```DOMParser```, which is what I continued to do from here on. Lesson learned.

<!-- Since I still needed to write the actual code concerning the specific triggers and events in which I would consequently append the last page to using ```replaceChild(a,b)```, I will be leaving it up to you here what you decide to do: either continue reading on the code where I append said pages, though without context of what the surrounding conditions mean, or go on to [the next step](#...) and read everything in order, where I will also briefly discuss the appending of the elements. -->

