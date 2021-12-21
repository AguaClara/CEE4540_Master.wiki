# Assignment logistics
* Work with your teammates to complete and submit this assignment
* Make it your goal to learn how to complete each step of the design


# You will learn how to
* show a water surface elevation
* place a linear flow meter in the entrance tank

# Part 1 - Feature Studio steps
Remove the printAnswer statements and the commented questions from the entrance tank design challenge leaving only the 10 or so lines of featurescript code used to design the entrance tank.
1. We need the minimum water level in the entrance tank (associated with zero flow through the plant) to be perhaps 10 cm. Create a new param called lfomHW_min with a default of 10 cm. (remember that the units of parameters are set by the name of the variable and thus lfomHW_min has units of meters). Modify the logic for the water depth to account for this increase in required water depth. When you make this change in featurescript the part studio should update and the entrance tank depth should increase. What is the new height of the entrance tank walls?
1. Our next task is to draw the water surface in the entrance tank and have it adjust as a function of the actual flow rate. Create a dimensionless parameter that represents the fraction of the design flow (Q_pi) that is passing through the entrance tank. Here we take advantage of the fact that any variable name that ends in _pi is dimensionless. Create an equation that calculates the depth of water in the entrance tank as a function of Q_pi. You can assume that the LFOM creates a linear relationship between flow rate and water depth. What is the depth of water in the entrance tank?
# Part 2 - Part Studio steps
1. Insert an LFOM into the entrance tank. You can add the LFOM to your custom feature list by searching for this [url](https://cad.onshape.com/documents/dee0144c157c5703f51281e7/w/a2ccabbc0ee38a095820fcd7/e/75288022c06a94b868c9d1ae). Use variables for the inputs of the LFOM except for the following that can be the default (Flow safety factor, minimum pipe nominal diameter, minimum spacing between orifices, maximum number of orifice rows, minimum number of orifice rows, maximum drill diameter). Use a mate connector to set the lfom location at the opposite end from the overflow and equal distance from the end and side walls
1. Create a hole for the LFOM pipe coupling through the bottom of the entrance tank using the Pipe Hole feature.
1. 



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