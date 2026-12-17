---
layout: page
title: Injection Molded Dice
---

_**Skills Used:**_
 - **_Flow Analysis_**
 - **_3D CNC Milling_**
 - **_DFM_**
 - _**DFM**_
 - _**DFM**_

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

The design worked! One of our personal goals for the project was to incorporate the recycling of PLA 3D prints into the process. We found varying success in this goal, and across dozens of shots, we got 4 PLA dice without any defects. When we purged the machine and loaded in ABS in preparation for the next group, the first and only all ABS shot made 4 dice without any defects. The press fit on the bottom piece was executed correctly, and the locational tolerancing of the dowels was effective in ensuring our sliding fit held true. The level of clearance selected and perpendicularity of the star positive and negative features was effective in cutting paper. Photograph of the final product Photographs of the manufacturing process CAD/renderings of your design CAM tool paths Exploded assembly drawing (see this tutorial for more on exploded views) Dimensioned drawings of final parts using GDT principles Any graphs or other analysis you completed

There were three main challenges we faced in designing this punch.

Locational Tolerancing
    As part of assembly, we needed locational features that would allow us to align the top and bottom pieces effectively. We were recommended a diamond and dowel pin approach by the class (the base assignment was just to make any box top and bottom that fit together), but those pins were not long enough to effectively align the two before punching out the paper, so we had to design around longer dowel pins from a cabinet of leftover pins. This meant that the locational tolerancing for all features (the star positive and negative, the center of the press fit hole for the dowel pins, and the center of the running fit hole for the pins had to be very good. Our sliding fit on the upper piece allowed for 0.2 thousandths on either side at MMC (more on this later). The x-y resolution of the CNC mill is 0.1 thou, so even if both holes were off, they would have worked effectively. We made sure to be extremely exact with the Heimer to prevent any user-added error on this.

Dowel Pin Force Fit/Sliding Fit
    Part of the requirements for the class was for us to use a force fit for any dowel pins we used. This meant that we had to have precision in our manufacturing of the holes. For this, we spot drilled the holes to ensure a surface for the drill bit to bite into, then used a 0.246" drill bit (~3% under reamer size), and finally used a 0.2495" reamer to bring our force fit to a level that would hold the dowel pin permanently but at a level that we could still press in the dowel pin with just an arbor press. For the sliding fit above, we did the same process, but ended with the 0.2505" reamer to ensure we were above the dowel pin's maximum diameter spec. According to McMaster, the dowel pins we had could be maximum 0.0003" over nominal (0.25"), so our hole needed to have a running fit that could accomodate this 0.3 thou, plus the +/- 0.1 thou for each hole at absolute MMC. This brought us to our 0.2505" hole sizing.

Star Positive/Negative Feature Clearance and Effectiveness
    In order to make a geometry that actually could cut paper put between the two box halves, we needed a fit that was very close. However, due to various factors - the locational deviation from the holes, the deflection of the end mill on both halves, and the locational deviation while making the star geometry - we could not make it too close, or else we would risk interference between the positive and negative geometry. Accounting for the potential locational deviation for each feature along with the tool deflection (calculated with this tool), we determined that a H8/f7 fit was the closest running fit we could achieve confidently. For the sake of CAD, we treated the negative feature as the hole, and just offset its shape by the upper bound of the offset for the hole (the upper bound because tool deflection should leave material behind, so the feature will most likely be smaller than in CAD). We did the opposite for the positive feature (offset by the lower bound of the offset for the shaft).

[Back to all projects →](https://cooperpenkava.github.io/projects/)
