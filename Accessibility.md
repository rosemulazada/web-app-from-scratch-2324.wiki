There were a few issues I had regarding accessibility. I had already made sure that all the images had alt text despite being some of them created (```createElement```) in the javascript. But there were bigger issues than that.

1. The Master Sword being lifted with a drag is what triggers the next page to be presented. This is not possible with a keyboard, rendering the entire application useless to those with a screenreader.
2. The cards could not be navigated with a screenreader: you could tab through them, but the text would not be read aloud.

Thankfully, I was able to find solutions for both that did not take away from the original intent of the interactions.

One, I will admit, was due to an oversight on my part: the second point. The sections that held the cards did not have proper aria-labels or tab-indexes. But they do now! So everything can be read.

The second point was not as simple as that, however, and I struggled with it for a long time.  