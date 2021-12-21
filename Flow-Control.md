# Assignment logistics
* Work with your teammates to complete and submit this assignment
* Make it your goal to learn how to complete each step of the design


# You will learn how to
* show a water surface elevation
* place a linear flow meter in the entrance tank
* add a scale so the plant operators can measure the plant flow rate.
* find an error in the design logic and then fix it!

# Part 1 - Feature Studio steps
Remove the printAnswer statements and the commented questions from the entrance tank design challenge leaving only the 10 or so lines of featurescript code used to design the entrance tank.
1. We need the minimum water level in the entrance tank (associated with zero flow through the plant) to be perhaps 10 cm. Create a new param called lfomHW_min with a default of 10 cm. (remember that the units of parameters are set by the name of the variable and thus lfomHW_min has units of meters). Modify the logic for the water depth to account for this increase in required water depth. When you make this change in featurescript the part studio should update and the entrance tank depth should increase. What is the new height of the entrance tank walls?
1. Our next task is to draw the water surface in the entrance tank and have it adjust as a function of the actual flow rate. Create a dimensionless parameter that represents the fraction of the design flow (Q_pi) that is passing through the entrance tank. Here we take advantage of the fact that any variable name that ends in _pi is dimensionless. Create an equation that calculates the depth of water in the entrance tank as a function of Q_pi. You can assume that the LFOM creates a linear relationship between flow rate and water depth. What is the depth of water in the entrance tank?
# Part 2 - Part Studio steps
1. Insert an LFOM into the entrance tank. You can add the LFOM to your custom feature list by searching for this [url](https://cad.onshape.com/documents/dee0144c157c5703f51281e7/w/a2ccabbc0ee38a095820fcd7/e/75288022c06a94b868c9d1ae). Use variables for the inputs of the LFOM except for the following that can be the default (Flow safety factor, minimum pipe nominal diameter, minimum spacing between orifices, maximum number of orifice rows, minimum number of orifice rows, maximum drill diameter). Use a mate connector to set the lfom location at the opposite end from the overflow and equal distance from the end and side walls
1. Create a hole for the LFOM pipe coupling through the bottom of the entrance tank using the Pipe Hole feature.
1. Our next goal is to create the water surface. 
    1. Begin by creating a sketch on the Front plane with a line that is the width of the tank and at the water surface. There are many ways to constrain the length of this line including using the end wall of the tank or the origin and then dimensioning the line to be #W long. 
    1. The height of the line above the tank bottom must be set using the dimensioning tool and the variable for the water height.
    1. Use the extrude tool with the "Surface" option to create a new surface starting from the line in the sketch and extending for the length of the tank (#L). 
    1. Rename "Surface 1" that is below the parts list at the left of the window to "water". 
    1. Edit the appearance of the surface to make it blue and 0.2 on the transparency scale so you can see through it.
1. Change Q_pi to 1. What is the distance between the inlet of the overflow pipe and the water surface?
1. Modify the design so the overflow inlet is 1 cm higher than the water surface at the design flow rate. Do this by creating an a new input parameter (call it overflowHSF)in FeatureScript and then adding that as an input to the Overflow Pipe feature.
1. Our next goal is to add a scale to the tank wall so the operator can easily tell what the flow rate is through the plant. 
    1. add the Scale feature ([Scale url](https://cad.onshape.com/documents/0c6bc037e5b8d08a1caf4140/v/872a9d15d7a49a67476bc88f/e/91885568f4458374dca82dcf)) to the custom feature list if needed.
    1. Use the Scale feature to label the left wall of the tank. Set the location with a mate connector in the bottom back left corner of the tank and then move the mate a distance W from the end of the tank and HW_min from the bottom of the tank.
    1. Rotate the scale around the z axis as needed so that it is vertical
    1. Rotate the text so it is horizontal.
    1. Set the maximum value on the scale to be the flow in L/s. Use Qm_max and divide it by (0.001 m^3/s) to make it dimensionless.
    1. Set the scale length to be equal to the lfomHL.
    1. Adjust the text height either with an equation (#lfomHL/15?) or manually.
1. Time to play with the design.
    1. What is the total cost of the Entrance Tank?
    1. Copy the required inputs from the FeatureScript notices at the bottom of the window
    1. Paste them into the [JSON formatter](https://jsonformatter.org/) and select "Format/Beautify"
    1. Change the lfomHL to 0.1 and then past the entire overrides string from the JSON formatter into the overrides at the top left of the Onshape window.
    1. Does the cost of the entrance tank increase or decrease with this change. Explain why!
    1. Revert to 20 cm of lfomHL and then increase the flow rate to 100 L/s. Find the error in the design that causes the tank to get deeper but the LFOM to not adjust to the correct elevation. 
    1. What caused this error (What did we forget to account for)?
    1. Fix the error by making a simple change to the FeatureScript.
    1. With Q_pi at 1, where is the water surface relative to the top row of orifices in the LFOM?
    1. Change Q_pi to 0. Where is the water surface relative to the bottom row of orifices in the LFOM? 
    1. Why are the orifices not centered vertically in their rows?




# rough idea
* add 10 cm below bottom of lfom and thus increase the depth of the entrance tank
* add lfom to entrance tank
* add water surface.
* Make water surface respond to Q_pi (equation for water depth linear with flow)
* Add a scale to the tank wall
* drain pipe?
* pipeline to extend lfom to enter flocculator?
 

 1. Pipeline (cad.onshape.com/documents/89bad90758e5bb705cfe2c7f)
  1. Print Design Output (cad.onshape.com/documents/1802d3650943f2f88dc71465)
  1. Debug part numbers (cad.onshape.com/documents/7a761c68d676ecc96febcf73)
  1. Volume-based PN (cad.onshape.com/documents/ffb530284922b4be381789f6)