The API I've used for my Zelda content and the JSON file I've used for my own data (name, age, etc.) have pretty much been retrieved in the same way, except one is local and the other is an actual API link. But I will briefly discuss each one. 

I've also written multiple async/await functions to retrieve data from different parts of the API. I could have done this in one function, but I decided that that was a lot of work, and that there was nothing wrong with simply making the page await all the promises to be returned before any actions were executed rather than making one call and filtering needlessly through a lot of data.

