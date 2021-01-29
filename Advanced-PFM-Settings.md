#### Random Seed (Long)
- Used to generate the random numbers used by the PFM, changing it will affect the final result. This change will normally be unnoticeable but in some instances will majorly affect the PFM's output depending on the setting used.

***

#### Desired Brightness (Integer - Min: 0 - Max: 255)
- How long to process the image.

***

#### Squiggle Length (Integer - Min: 1)
- How often to lift the pen and move to the next darkest area.

***

#### Adjust Brightness (Integer - Min: 1, Max: 255)
- How much to brighten the reference image for each line, affects how often the PFM will draw over the same area.

***

#### Tests (Integer - Min: 1, Max: 720)
- When the PFM is looking for next darkest path, this value affects how many directions it should test. It can subtle change overall accuracy of the image, for a final render a higher value is recommended.

***

#### Min Line Length (Integer - Min: 1)
- Alongside "Max Line Length" this setting alters the length of lines and the number of lines needed for the final drawing, high values will not trace the image properly.

#### Max Line Length (Integer - Min: 1)
- Alongside "Min Line Length" this setting alters the length of lines and the number of lines needed for the final drawing, high values will not trace the image properly.

***

#### Squiggles till first change (Integer - Min: 1)
- How many lines to draw before changing the delta angle.



