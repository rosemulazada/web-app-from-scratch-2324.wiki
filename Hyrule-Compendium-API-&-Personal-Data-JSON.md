The API I've used for my Zelda content and the JSON file I've used for my own data (name, age, etc.) have pretty much been retrieved in the same way, except one is local and the other is an actual API link. But I will briefly discuss each one. 

I've also written multiple ```async/await``` functions to retrieve data from different parts of the API. I could have done this in one function, but I decided that that was a lot of work, and that there was nothing wrong with simply making the page await all the promises to be returned before any actions were executed rather than making one call and filtering needlessly through a lot of data.

A link to the Hyrule Compendium API Docs can be found [here.]() This can, of course, also be retrieved later on from either my ```README.md``` or the [External Data Sources](link) tab at a later time.

When I started, I had a bit of a different vision for my code: I figured that I could retrieve different entries of monsters from the game from one link: and that would be my only API. I wrote an ```async/await``` function that took an ```entryNumber``` as a parameter, and passed the entryNumber of the monster that I wanted to retrieve to the function on ```DOMContentLoaded```

``` js
document.addEventListener("DOMContentLoaded", () => {
  console.log("page is fully loaded");
  getHyruleCompendiumAPI(12);
  getHyruleCompendiumAPI(13);
});

async function getHyruleCompendiumAPI(entryNumber) {
  let data = {};
  // store await fetch in the response variable
  const response = await fetch(
    `https://botw-compendium.herokuapp.com/api/v3/compendium/entry/${entryNumber}?game=botw`
  );
  // assign response.json() to let data, but only when the data is retrieved
  data = await response.json();
  // log the data so i can inspect its structure
  console.log(data);
  // create an imageElement
  const imageElement = document.createElement("img");
  // set a variable for the imageElement path
  var imagePath = data.data.image;
  // log it so I can see whether or not i had succesfully accessed the link before i make the effort to navigate all the way to that page the image should be appended to
  console.log("IMAGE PATH:", imagePath);
  // set image src to be the path to the image which we stored dynamically
  imageElement.src = `${imagePath}`;
  // append the image
  cardsRevealedScene.appendChild(imageElement);
}
```

Later on, I scrapped appending it to the cardsRevealedScene variable directly and decided it was time to put it into the actual cards because now it was just being added to the bottom of the page.
```js
itemPopup.addEventListener("click", () => {
  bodyElement.replaceChild(cardsRevealedScene, itemPopup);
  // i retrieved the flip cards by classname, which gave me back a HTMLCollection that i could loop over.
  flipCard = document.getElementsByClassName("flip-card__back-side");

  // for every flip card, do the following
  for (let i = 0; i < flipCard.length; i++) {
    // console log the corresponding index of flip card that you are on, so i can check if you got them all
    console.log(flipCard[i]);
    // ... left off here
    flipCard[i].appendChild(imageElement.cloneNode());
    let dynamicImageEntry = document.createElement("img");
    let h2Element = document.createElement("h2");
    console.log(h2Element);
    h2Element.textContent = `${allEntryData[i].apiData.name}`;
    dynamicImageEntry.src = `${allEntryData[i].dynamicImagePath}`;
    flipCard[i].appendChild(h2Element);
    flipCard[i].appendChild(dynamicImageEntry.cloneNode());
  }
});
```
 For each index of flip card, I appended the same image to the cards. This wa

I had to end up scrapping this code, but it was valuable in teaching me how to handle the API for when I later on ended up getting the actual API content I wanted to use.