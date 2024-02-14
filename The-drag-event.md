This code was heavily sourced from [the original by W3Schools,](https://www.w3schools.com/howto/howto_js_draggable.asp) a site I generally try to avoid for solutions in favor for more modern alternatives like MDN, but I found that this was a very straight forward approach to dragging that doesn't depend on any libaries like ```draggable.js```

At first, I played around in their remote editor (which I didn't know they had but it was quite nice to play around in without being worried about losing my work!) I've set it up in a [CodePen](https://codepen.io/roza-m/pen/abMPBqz?editors=1010) to see the base code I ended up putting into this project as a foundation to work up from. I focused on simply making something happen once you had dragged a certain amount. Beware the sudden, bright red background.

```js
function draggableElement(draggableElementEvent) {
  var pos1 = 0;
  //   pos2 = 0,
  //   pos3 = 0,
  //   pos4 = 0;

  // check for both mousedown and touchstart events
  if (document.getElementById("master-sword")) {
    draggableElementEvent.addEventListener("mousedown", dragMouseDown);
    draggableElementEvent.addEventListener("touchstart", dragMouseDown);
  }

  function dragMouseDown(e) {
    e.preventDefault();
    // check if the event is a touch event and get the correct coordinates
    // var clientX = e.clientX || e.touches[0].clientX;
    var clientY = e.clientY || e.touches[0].clientY;

    // pos3 = clientX;
    pos4 = clientY;

    document.addEventListener("mouseup", closeDragElement);
    document.addEventListener("touchend", closeDragElement);
    document.addEventListener("mousemove", elementDrag);
    document.addEventListener("touchmove", elementDrag);
  }

  function elementDrag(e) {
    // e.preventDefault();
    // Check if the event is a touch event and get the correct coordinates
    // var clientX = e.clientX || e.touches[0].clientX;
    var clientY = e.clientY || e.touches[0].clientY;

    // pos1 = pos3 - clientX;
    pos2 = pos4 - clientY;
    // pos3 = clientX;
    pos4 = clientY;

    draggableElementEvent.style.top =
      draggableElementEvent.offsetTop - pos2 + "px";
    draggableElementEvent.style.left =
      draggableElementEvent.offsetLeft - pos1 + "px";
    // console.log(pos4);

    var bodyElement = document.getElementsByTagName("body")[0];
    function switchScenes() {
      bodyElement.innerHTML = DYNAMIC_DATA.Pages["cards-revealed"];
      bodyElement.classList.remove("master-sword-main-transition");
      function play() {
        var audio = new Audio("../docs/assets/audio/reveal-audio.mp3");
        audio.play();
      }
      play();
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

    if (clientY < 500 && !hasInteracted) {
      hasInteracted = true;
      bodyElement.classList.add("master-sword-main-transition");
      setTimeout(switchScenes, 8000);
      checkHasInteracted();
    }
  }

  function closeDragElement() {
    document.removeEventListener("mouseup", closeDragElement);
    document.removeEventListener("touchend", closeDragElement);
    document.removeEventListener("mousemove", elementDrag);
    document.removeEventListener("touchmove", elementDrag);
  }
}
```