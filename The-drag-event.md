This code was heavily sourced from [the original by W3Schools,](https://www.w3schools.com/howto/howto_js_draggable.asp) a site I generally try to avoid for solutions in favor for more modern alternatives like MDN, but I found that this was a very straight forward approach to dragging that doesn't depend on any libaries like ```draggable.js```

At first, I played around in their remote editor (which I didn't know they had but it was quite nice to play around in without being worried about losing my work!) I've set it up in a [CodePen](https://codepen.io/roza-m/pen/abMPBqz?editors=1010) to see the base code I ended up putting into this project as a foundation to work up from. I focused on simply making something happen once you had dragged a certain amount. Beware the sudden, bright red background.

In the below code block, I've kept the original code and commented out what I changed or didn't use, and explained with annotations.

```js

// make the "master-sword-container" draggable
draggableElement(document.getElementById("master-sword-container"));

// make element draggable
function draggableElement(draggableElementEvent) {
  // initial position variables
  var pos1 = 0;
  // commented out redundant code
  // pos2 = 0,
  // pos3 = 0,
  // pos4 = 0;

  // if element#master-sword exists
  if (document.getElementById("master-sword")) {
    // add eventlisteners for mousedown and touchstart (responsive to mouse & finger touch)
    draggableElementEvent.addEventListener("mousedown", dragMouseDown);
    draggableElementEvent.addEventListener("touchstart", dragMouseDown);
  }

  // event handler for mousedown event
  function dragMouseDown(e) {
    // prevent default because cannot drag element otherwise
    // e.preventDefault();
    // clientX commented out because code only allows movement in the Y-axis
    // var clientX = e.clientX || e.touches[0].clientX;
    var clientY = e.clientY || e.touches[0].clientY;

    // same story here with the X-axis
    // pos3 = clientX;
    pos4 = clientY;

    // add event listeners for mouseup/touchend and move events
    document.addEventListener("mouseup", closeDragElement);
    document.addEventListener("touchend", closeDragElement);
    document.addEventListener("mousemove", elementDrag);
    document.addEventListener("touchmove", elementDrag);
  }

  // event handler for mousemove and touchmove events
  function elementDrag(e) {
    // preventDefault is redundant because there is no text to be 'accidentally' selected or anything of the sort that conflicts with the intended result
    // e.preventDefault();
    // check if event is a touch event and get the correct coordinates
    // var clientX = e.clientX || e.touches[0].clientX;
    var clientY = e.clientY || e.touches[0].clientY;

    // pos1 = pos3 - clientX;
    pos2 = pos4 - clientY;
    // pos3 = clientX;
    pos4 = clientY;

    // update the element's position
    draggableElementEvent.style.top =
      draggableElementEvent.offsetTop - pos2 + "px";
    draggableElementEvent.style.left =
      draggableElementEvent.offsetLeft - pos1 + "px";

    // store body element in variable
    var bodyElement = document.getElementsByTagName("body")[0];

    // switch scenes and play audio, will be explained two steps after this one, 
    but irrelevant for this step
    function switchScenes() {
      // Replace body content with "cards-revealed" page
      bodyElement.innerHTML = DYNAMIC_DATA.Pages["cards-revealed"];
      bodyElement.classList.remove("master-sword-main-transition");

      // audio related
      function play() {
        var audio = new Audio("../docs/assets/audio/reveal-audio.mp3");
        audio.play();
      }
      play();
    }

    // audio and dynamic html related, irrelevant for this section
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

    // same as above
    if (clientY < 500 && !hasInteracted) {
      hasInteracted = true;
      bodyElement.classList.add("master-sword-main-transition");
      setTimeout(switchScenes, 8000);
      checkHasInteracted();
    }
  }

  // event handler for mouseup and touchend events
  function closeDragElement() {
    // remove event listeners for cleanup
    document.removeEventListener("mouseup", closeDragElement);
    document.removeEventListener("touchend", closeDragElement);
    document.removeEventListener("mousemove", elementDrag);
    document.removeEventListener("touchmove", elementDrag);
  }
}
```