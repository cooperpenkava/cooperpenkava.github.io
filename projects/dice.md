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

The design worked! One of our personal goals for the project was to incorporate the recycling of PLA 3D prints into the process. We found varying success in this goal, and across dozens of shots, we only got 4 PLA dice without any defects. When we purged the machine and loaded in ABS in preparation for the next group, the first and only all ABS shot made 4 dice without any defects. We believe this is because the ground 3D prints were much less than the plastic nurdles the machine preferred, and because our system lacks an auger to compress the , a lot of air made it into the shots on almost every shot.

There were three main challenges we faced in designing this punch.

1. Dice Geometry  
    Because the dice are cubes and we need each of their surfaces to be at a 5 degree angle, we have to need to align one of their primary diagonals with the vertical direction of the stock, as they would be oriented if you spun each die on one of its corners. This also ensures that small pips (the indent dots) can just out from the surface, and each face will be angled enough that ball end mill will be able to travel around it. Unfortunately, a side effect of this is that your zero angle transition line (the ideal place for the parting line) travels up and down tracing around the die. This is why each die gets 3 positive and 3 negative features, with identical opposites on the other half of the mold. 

2. Given Stock  
    Both halves had to be machined from a 4"x6"x2" aluminum blank, and our injection mold set up needs our blanks stack to be 4" tall. Because one of our operations cut height from the blank (when creating the positive features), we needed to bring it back to the 4" height. We have unused blanks in multiples of 0.5". This meant that we had to face off even more height in order to achieve the 4" requirement but using the other blanks as shims. In CAM, we did this via the setup, just by setting our stock box to be offset from the CAD such that the CAM needed to cut more during its first removal operation. Fortunately, the sprue hole was pre cut in the direct center of the blank, so we just needed to design around that in CAD. (This was an efficiency thing so teams in the class had to reposition the locational jig for their mold.) My partner and I were both responsible for one of the mold halves, and we needed them to go together with virtually no gap. We designed the molds in Solidworks using the mold tools so all geometry would interface perfectly in theory, and then we zeroed from the center of our blank in order to minimize error. Our machining time was 2 hour and 2 minutes for each half, not including the setup time.

3. PLA  
    One of my partner and I's personal goals was to make our dice from discarded 3D prints. This came with a slew of difficulties along the way. We needed to get the 3D prints into small, uniform(-ish) pieces so that they would flow and combine nicely in the injection molder. We knew we were taking more of a risk because our injection molder lacks an auger to help compress any pieces that weren't completely uniform, but we went ahead with the idea anyway in the name of creating sustainable systems. We tried cutting the plastic in an old food processer, but it didn't shred it very well and dragged the PLA against the side of the walls until it softened from the heat and started blobbing up with the other pieces. We found that putting mostly flat prints into a paper shredder turned out with very uniform pieces, so we used this approach to make our nurdle substitute. Then, starting from some plastic recommendations we got from Facebook and Reddit and moving to experimenting on our own, we found that 405 degrees Fahrenheit at 10 tons of injection pressure seems to work best for our setup and material combination. We got a _lot_ of short shots, which improved marginally when we let the mold get extremely hot, and improved a little more after milling out our runners with the 1/4" ball mill on the manual mill, but ultimately we conclude that there was too much air in the plastic to get a complete shot without getting very lucky.

[For Our Design Review (w/ more pictures of CAM, Flow Sims, ...) →](https://docs.google.com/presentation/d/1x4ouFoByTV10oKRmPmFubcXQa4NiTthYb5_ZAWGAn_c/edit?usp=sharing)  
[For More Pictures →](https://photos.app.goo.gl/mvRPS5CNvKqQnsPB7)  
[Back to all projects →](https://cooperpenkava.github.io/projects/)  
