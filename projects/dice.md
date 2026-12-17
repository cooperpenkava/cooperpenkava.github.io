---
layout: page
title: Injection Molded Dice
---

_**Skills Used:**_
 - **_Flow Analysis_**
 - **_3D CNC Milling_**
 - **_Injection Molding_**
 - _**Draft Analysis**_
 - _**CAM Toolpath Optimization**_

<div class="gallery-hero">
  <a href="/assets/dice-images/dice-big.JPG" class="glightbox" data-gallery="my-gallery">
    <img src="/assets/dice-images/dice-big.JPG" class="hero-main" alt="Main Image">
  </a>
  <a href="/assets/dice-images/dice-1.png" class="glightbox" data-gallery="my-gallery">
    <img src="/assets/dice-images/dice-1.png" class="thumb" alt="Thumbnail 1">
  </a>
  <a href="/assets/dice-images/dice-2.jpeg" class="glightbox" data-gallery="my-gallery">
    <img src="/assets/dice-images/dice-2.jpeg" class="thumb" alt="Thumbnail 2">
  </a>
  <a href="/assets/dice-images/dice-3.png" class="glightbox" data-gallery="my-gallery">
    <img src="/assets/dice-images/dice-3.png" class="thumb" alt="Thumbnail 3">
  </a>
</div>

For my Design for Manufacturing class, another student and I made an injection mold for dice, with a sprue and runners that allowed plastic to flow from an injection molder into the dice cavities.

Given that the two pieces had to come together to act as an injection mold, we built our design requirements around this. Our design needed to:
* Interface together with (virtually) no gap
* Accommodate a sprue hole located in the direct center of the mold
* Be manufacturable from two pieces of 4"x6"x2" aluminum square stock
* Mold must be manufacturable entirely on the CNC Mill
* Consist of only two distinct pieces after assembly (any dowel pins used must be permanently fixed to a block)
* External parts (i.e. dowel/diamond pins) may only be fixed with fits - no adhesives.
* All cavity surfaces must have at least 5 degree draft

The design worked! One of our personal goals for the project was to incorporate the recycling of PLA 3D prints into the process. We found varying success in this goal, and across dozens of shots, we only got 4 PLA dice without any defects. When we purged the machine and loaded in ABS in preparation for the next group, the first and only all ABS shot made 4 dice without any defects. We believe this is because the ground 3D prints were much less than the plastic nurdles the machine preferred, and because our system lacks an auger, a lot of air made it into the shots on almost every shot.

There were three main challenges we faced in designing this punch.

Dice Geometry
    Because the dice are cubes and we need each of their surfaces to be at a 5 degree angle, we have to need to align one of their primary diagonals with the vertical direction of the stock, as they would be oriented if you spun each die on one of its corners. This also ensures that small pips (the indent dots) can just out from the surface, and each face will be angled enough that ball end mill will be able to travel around it. Unfortunately, a side effect of this is that your zero angle transition line (the ideal place for the parting line) travels up and down tracing around the die. This is why each die gets 3 positive and 3 negative features, with identical opposites on the other half of the mold. 

Given Stock
    blah blah 6x4x2, but our injection mold set up needs to be 4" tall. We have unused blanks in multiples of 0.5". This meant that we had to face off height via the setup in CAM in order to bring it up to the height requirement. the sprue hole was pre cut, and we needed to get it 

PLA
    blah blah air in PLA

[For More Pictures →](https://photos.app.goo.gl/mvRPS5CNvKqQnsPB7)
[Back to all projects →](https://cooperpenkava.github.io/projects/)
