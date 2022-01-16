# Assignment logistics
* Work with your teammates to complete and submit this assignment
* Make it your goal to learn how to complete each step of the design

# You will learn how to
* design a hydraulic flocculator for plants with flows greater than about 100 L/s and up to about 10,000 L/s! (Only limited by the depth of water that the tank walls in our parts database can withstand.) 
* apply different constraints to obtain different design options
* Use what you've learned previously to create the design without having every step detailed in the directions
* Compare the cost of your design with the AguaClara Horizontal-Vertical Flocculator

# Overview
The largest AguaClara hydraulic flocculator has a maximum flow rate of 60 L/s and uses the Horizontal-Vertical geometry. For flows greater than 100 L/s the Horizontal-Horizontal geometry becomes viable. The simplest option for the Horizontal-Horizontal geometry is to use the same material for the baffles as for the tank walls and to use a simple tank with a flat bottom (rather than sloping the bottom to attempt to match the water surface slope). Your task will be to create that design. 

You may recall that the baffle loss coefficient is a function of the H/S ratio. We will sidestep that issue with this design by simply using an H/S ratio that is larger than 6.

# Part 1 - Feature Studio steps
As you are developing code create it in small pieces and verify as you go that there are no errors.
Use the find (cntr - f) and the + (under the search box) to get the replace box to replace "Template" with 
1) The water elevation is a flocculator is controlled by the water elevation in the downstream sedimentation tank because we can't have a sudden decrease in water elevation (a waterfall!) because that would break up the flocs. The water depth increases as we move upstream in the flocculator because potential energy is being lost to heat as the water is being deformed. This increase in water elevation results in the flow area increasing and the velocity decreasing as we move upstream. This would result in less energy loss set the port height to be equal to the target width of the flow so that the 

1) Design a drain for the tank?  

# Part 2 - Part Studio steps
1) Copy the overrides from the FeatureScript notices into the overrides configuration. This should result in no warning messages in the FeatureScript notices.

use the civil tank feature to draw the flocculator tank. Note that the civil tank has an option for ports that can be used to turn the internal tank walls into baffles. Initially set the port height to be the same as the tank wall height so that 
1) Find the optimal water depth for a 100 L/s flocculator
1) compare cost of a 


# Below is draft of possible future assignment
Given a flocculator designed by AIDE (S, HE, Q, Nbaffles), calculate (V, theta, G, Gtheta, HL, VOL)

Compare cost of the flocculator as a function of HL
An important design constraint that is not well characterized is the maximum G that can be used. The maximum G determines the size of the flocs entering the sedimentation tank. If those flocs are too small to be captured by the plate settlers, then those flocs aren't effectively captured by the sedimentation tank and will contributed to the settled water turbidity. The sedimentation velocity of a floc (and hence its ability to be captured by the plate settlers) is a function of its size AND its density. Flocs that are made of clay and coagulant are more dense than flocs that are made of organic matter and coagulant. Your task is to explore how the flocculator design changes if the maximum velocity gradient is reduced from 200 Hz to 100 Hz and then to 50 Hz. Describe the changes in the flocculator and answer these questions for a vertical-horizontal flocculator.
1) When you vary G_max, should you keep theta constant or Gtheta constant? Explain why!
1) Why does the HE increase as G_max is decreased?
1) Why does the volume of the flocculator increase as G_max is decreased?
1) Does the number of baffles increase, decrease, or stay the same? Can you explain why? Find or derive an equation to calculate Gtheta for a single baffle to explain this!
1) How much does the cost of the flocculator change when G is reduced from 100 Hz to 50 Hz?