# Improved Entrance Tank
The AguaClara Entrance tank needs to be redesigned to allow more space for the inlet pipe, for a system to reduce turbulence, and for a trash rack system that can easily be cleaned while preventing any debris from entering the plant during a storm event. 

# 180+ L/s Flocculator
Vertical flow flocculators with limited channel width are unable to handle high flows. 
Create the design algorithms to scale horizontal flow hydraulic flocculators. The algorithm should be able to handle flows from the maximum flow for vertical flow flocculators (around 180 L/s) to the largest flows required by cities. The equation that describes the transition from vertical to horizontal flow is

![](https://latex.codecogs.com/gif.latex?%24%24Q%20%3D%20%5Cfrac%7BW_%7BMax%7DH_e%7D%7B%5CPi_%7BHS_%7BMin%7D%7D%20%7D%20%5Cleft%28%20%5Cfrac%7B2%20H_e%20g%5E2%20h_e%5E2%7D%7BK%28G%5Ctheta%29%5E2%20%5Cnu%7D%20%5Cright%29%5E%5Cfrac%7B1%7D%7B3%7D%24%24)

For higher flows the horizontal flow flocculator will work because He (horizontal distance between flow expansions) can be increased without limit to ensure that H/S is greater than 3 (remember H is now the channel width!). The flocculator can use masonry walls for the baffles. There may be other options to explore as well.

# High flow CDC
Design a CDC for flows above 100 L/s.
Determine when a larger float valve is required and locate an appropriate option.
Identify the largest dosing tube that can practically be used. This will depend on the maximum length of straight wall that is at an appropriate location for the doser in a large plant.
Determine the number of dosing tubes that will be required as a function of plant flow rate and estimate the maximum plant size for which the CDC is appropriate. Explore alternative dosing systems that will follow the plant flow rate and will not require electricity. Keep in mind that we are seeking a solution for a 430 L/s plant!


# Removal of pesticides
1. Pick a pesticide that is present in Honduran surface waters.
1. Find information on the partitioning of this pesticide between activated carbon and aqueous phase
1. Estimate the mass of activated carbon required per liter of water treated
1. Compare options for powdered vs granular activated carbon and recommend the best option
1. Estimate the cost per million liters of treated water
1. Recommend either next steps for research or a design that could be piloted at Zamorano University

# UV disinfection to replace chlorination
1. Develop the design algorithm for UV disinfection units that takes into account UV absorbance of the water and target UV dosing.
1. Determine the equivalent energy input in J/L and as meters of elevation
1. Estimate the cost per million liters of treated water and compare with chlorine
1. Compare performance based on expected public health outcomes.
***


# Improve sedimentation tanks

* Design new geometry for built in place sedimentation tanks based on what we learned during the summer of 2019
* deeper floc blanket
* shallower tube settlers
* New method to control floc blanket depth

# Work with partner organizations to create a specific plant design
* Bahir Dar University in Ethiopia
* Pilot project in Colombia
* Pilot project in Cambodia


# Design an AguaClara plant on a skid for deployment in the US
* 10’ x 40’ container plant
* Design a compact AguaClara plant in a container. Consider fold out walkways and a tent style roof. This would be for the US market and for rapid deployment. 

# Invent a 100 L/s sedimentation tank without interior dividing walls
For plants with flows above 120 L/s it will be very attractive to simplify the internal geometry of the sedimentation tanks. Devise a system that would ensure floc blanket formation, hydraulic sludge removal, and uniform flow through the sedimentation tank. Explore options for fabricating the bottom geometry that would start with a flat concrete tank floor. Draw your proposed design using Onshape and develop equations for the important dimensions using Python. 
This design will also be applicable to upgrades for facilities that have conventional sedimentation tanks. Consider designing an upgrade to the Cornell Water Filtration Plant to add floc blankets and tube settlers to their sedimentation tank.