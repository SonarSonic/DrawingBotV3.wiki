#### Random Seed
Used to generate the random numbers used by the PFM, changing it will affect the final result. This change will normally be unnoticeable but in some instances will majorly affect the PFM's output depending on the setting used.

(Long)

***

#### Desired Brightness
How long to process the image.

(Integer - Min: 0 - Max: 255)

***

#### Squiggle Length
How often to lift the pen and move to the next darkest area.

(Integer - Min: 1)

***

#### Adjust Brightness
How much to brighten the reference image for each line, affects how often the PFM will draw over the same area.

(Integer - Min: 1, Max: 255)

***

#### Neighbour Tests
When the PFM is looking for next darkest path, this value affects how many directions it should test. It can subtle change overall accuracy of the image, for a final render a higher value is recommended.

(Integer - Min: 1, Max: 720)

***

#### Min Line Length
Alongside "Max Line Length" this setting alters the length of lines and the number of lines needed for the final drawing, high values will not trace the image properly.

(Integer - Min: 1)

#### Max Line Length
Alongside "Min Line Length" this setting alters the length of lines and the number of lines needed for the final drawing, high values will not trace the image properly.

(Integer - Min: 1)

***

#### Squiggles till first change
How many lines to draw before changing the delta angle.

(Integer - Min: 1)



