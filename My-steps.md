To start with, I quite quickly gained a vision for what I wanted to achieve with my personal site, as inspired by [a YouTube video](https://www.youtube.com/watch?v=OenXGHmL48U&list=PL6UM04F9igDbjpbkKYuFnUvn6eNGOJlHT&index=12) I watched in my free time when I was wanting to learn up on what neat little tricks I could add to my arsenal, primarily of CSS tricks.

Curious about this concept, it was the first thing I put into my code, just to have some content to start off with. I wouldn't start implementing anything serious into this section until after I had set up a nice navigation, which we'll get into after this.

If you'd like to skip ahead, here's a little index.
1. [The Start: Flip Cards](#The-start)
2. [Dynamic page loading](#Dynamic-page-loading)

### The start
This was the start I made.
```html
<section class="cards-container" role="list">
  <section class="flip-card box" aria-label="Flip Card">
    <section class="flip-card__front-side">
    </section>
  <section class="flip-card__back-side"></section>
</section>
```
This was the basic setup for the HTML: a container for all the cards (I've picked out just one for the sake of this example), a container for the card itself, with inside of that, another two sections. One representing the front of the card, and another representing the back. It's content, I would add later, but for now, a simple 'Front' and 'Back' text inside the respective sections to make them easily recognisable and a darker color added to the back card would suffice.

The magic with this little snippet of code lies in the CSS. There is more to the CSS, of course, but I've chosen to display the relevant properties to convey the code.
```css
flip-card {
  perspective: 200rem;
}

.flip-card__front-side {
  transform: rotateY(0deg);
}

.flip-card__back-side {
  transform: rotateY(-180deg);
}

.flip-card:hover .flip-card__front-side,
.flip-card:focus .flip-card__front-side {
  transform: rotateY(180deg);
}

.flip-card:hover .flip-card__back-side,
.flip-card:focus .flip-card__back-side {
  transform: rotateY(0deg);
}
```
The ```:focus``` pseudo-element is added for accessibility's sake. First and foremost, position the front- and backside of the card over top of one another so you can only see the front card. Secondly, rotate the backside of the card by -180deg in the Y-axis, meaning that it's essentially vertically mirrored. When you hover over the **entire** card element, the back of the card will rotate itself to 0 degrees in the Y-axis, meaning that the card is now no longer mirrored horizontally (as to say that it is readable, not flipped text). Simultaneously, the card that was initally in front, rotates by 180 degrees in the Y-axis, effectively taking the place of the **previously** 'Back' card. When these two animations happen simultaneously, it appears as though you are flipping a card! 

The ```position``` property sets the perspective value for the 3D space. The higher the value, the less pronounced the 3D effect will be. In the sample code I've presented, ```200rem``` means the perspective point is set at a distance of 200 times the size of the root element's font size, this being ```16px``` by default. This allows for a more subtle 3D effect.

Furthermore, I added some media queries to make the list of cards horizontally scrollable and thus responsive for mobile devices, while ommitting this functionality on desktop and simply displaying the cards as is on there since of course there is more room for the cards. I liked the look of having a card take up the entire screen on mobile more, while teasing the existence of other cards on the right side.

Now I had this part set up. Time for the navigation.

***

### Dynamic page loading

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

