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

