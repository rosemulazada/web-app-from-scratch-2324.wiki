The API I've used for my Zelda content and the JSON file I've used for my own data (name, age, etc.) have pretty much been retrieved in the same way, except one is local and the other is an actual API link. But I will briefly discuss each one. 

I've also written multiple ```async/await``` functions to retrieve data from different parts of the API. I could have done this in one function, but I decided that that was a lot of work, and that there was nothing wrong with simply making the page await all the promises to be returned before any actions were executed rather than making one call and filtering needlessly through a lot of data.

A link to the Hyrule Compendium API Docs can be found [here.](https://gadhagod.github.io/Hyrule-Compendium-API/#/compendium-api?id=compendium-api) This can, of course, also be retrieved later on from either my ```README.md``` or the [External Data Sources](https://github.com/rosemulazada/web-app-from-scratch-2324/wiki/External-Data-Sources) tab at a later time.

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

I experimented with the allEntryData array that contained literally every entrys data in an array so that I could loop over it and append it by index as you can see below. This was cool and useful to learn, but ended up being unnecessary due to a change in concepts. I struggled for a long time with the error that it was repeating a console.log many, many times over and over again, which I managed to fix by using await. This happened while I was writing a setup for the dynamic image loading using allEntryData.

The test code
```js
 allEntryData.push({
    entryNumber: entryNumber,
    data: data,
    dynamicImagePath: dynamicImagePath,
  });
}

document.addEventListener("DOMContentLoaded", async () => {
  // ik roep de data vooraf op, zodat de pagina de benodigde data om in te laden al heeft.
  // voer de benodigde entryNumbers in.
  // await the data before doing anything with it.
  await getHyruleCompendiumAPI(155);
  await getHyruleCompendiumAPI(156);
  await getHyruleCompendiumAPI(157);
  await getHyruleCompendiumAPI(158);
  console.log("ALL ENTRY DATA", allEntryData);
  for (let i = 0; i < allEntryData.length; i++) {
    console.log("allEntryData logged with for loop");
  }
});

```

The actual code that appended the respective images and text over the cards
```js

itemPopup.addEventListener("click", () => {
  bodyElement.replaceChild(cardsRevealedScene, itemPopup);
  // i retrieved the flip cards by classname, which gave me back a HTMLCollection that i could loop over.
  flipCard = document.getElementsByClassName("flip-card__back-side");

  // for every flip card, do the following
  for (let i = 0; i < flipCard.length; i++) {
    // console log the corresponding index of flip card that you are on, so i can check if you got them all
    console.log(flipCard[i]);
    // for every index of the card, append the respective name and image of the associated entry to the card 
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
For each index of flip card, I appended the different images and text to the cards. 

I had to end up scrapping this code, but it was valuable in teaching me how to handle the API for when I later on ended up getting the actual API content I wanted to use.

**Here is the code I actually ended up using for my API's:**
```js
async function getGuardianInformation() {
  const response = await fetch(
    `https://botw-compendium.herokuapp.com/api/v3/compendium/entry/guardian_stalker`
  );
  // store data in let guardianData
  guardianData = await response.json();
  // log it so i can easily see what i need to access later on.
  console.log("GUARDIAN DATA:", guardianData);
}

// get information about the item guardian shield
async function getGuardianShield() {
  const response = await fetch(
    `https://botw-compendium.herokuapp.com/api/v3/compendium/entry/guardian_shield`
  );
  // store data in variable guardianShieldData
  let guardianShieldData = await response.json();
  // log to view data structure
  console.log("GUARDIAN SHIELD DATA:", guardianShieldData);
  // for ease of adding a .src to an image element i will create later, i store it here since it's only one image.
  guardianShieldImgPath = guardianShieldData.data.image;
}

// get personal json file from repo
async function getPersonalData() {
  const response = await fetch("./assets/data-json/personal-data.json");
  // store in let personalData
  personalData = await response.json();
  // log BIO to see ahead of time before i even access the page i need it for whether or not it is found.
  console.log("MY BIO", personalData.favcharactersbio);

  // here, i create a p element and store the necessary data from the json ahead of time, just for ease so i know where to find it should i need to make changes.
  p = document.createElement("p");
  // i use innerHTML here specifically over textContent because the text being appended contains HTML elements that were initially being loaded as strings.
  p.innerHTML = `${personalData.favcharactersbio}`;
  console.log("paragraph", p);
}
// since getGuardianShield and getGuardianInformation are not local files like getPersonalData, i await the promise before any actions are undertaken.
// i do this because, when you would go through the page too fast (fast meaning before the api can retrieve its necessary data, which realistically
// would never happen because it takes 8 seconds) before you can even go to the second page which you still have to go through before you go to the third),
// it still bothered me while editing.
// now, the any images i retrieve from the API will not be appended until the data is ready and the promise is fulfilled.
document.addEventListener("DOMContentLoaded", async () => {
  await Promise.all([getGuardianShield(), getGuardianInformation()]);
  await getPersonalData();
});
```


