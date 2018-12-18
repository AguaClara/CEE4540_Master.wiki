# 10’ x 40’ container plant
Design a compact AguaClara plant in a container. Consider fold out walkways and a tent style roof. This would be for the US market and for rapid deployment. 


# Data analysis of [water treatment plant performance](http://aguaclara.github.io/index.html). 
* Are plant operators adjusting the coagulant dose appropriately when turbidity changes?
* Compare the reported coagulant dose to the dose predicted from the AguaClara flocculation model. A complication here is the unknown dissolved organic matter, DOM, contribution to coagulant demand.
* Analyze Cornell University Water Filtration Plant data. They may have UV 254 absorbance data that could be used as a measure of DOM.


# Solve the flocculation model for the required coagulant dose. 
The flocculation model equations currently predict performance as a function of coagulant dose. Create the reverse solution and solve for coagulant dose. This is what the plant operators need based on the turbidity, Natural Organic Matter surface area, and flocculator characteristics. This is probably too simple for a capstone because it likely only requires use of a scipy root finding method.

# Create a modular design for PF300 plants
* Use a manifold between flocculation and sedimentation and between sedimentation and filtration so that any unit can be taken out of service.
* Invent a method to flocculate to waste, settle to waste, and filter to waste. These waste methods must maintain water levels and operation of upstream processes. Use hydraulic systems that are similar to what is used in Built in Place AguaClara plants.
* Determine whether a single flocculator is replaced whenever the plant is upgraded with another PF300 unit or if each PF 300 has its own flocculator. 
* Ensure that your design thoroughly mixes the coagulant with the flow before the flow is split.

# Invent a 100 L/s sedimentation tank without interior dividing walls
For plants with flows above 120 L/s it will be very attractive to simplify the internal geometry of the sedimentation tanks. Devise a system that would ensure floc blanket formation, hydraulic sludge removal, and uniform flow through the sedimentation tank. Explore options for fabricating the bottom geometry that would start with a flat concrete tank floor. Draw your proposed design using Onshape and develop equations for the important dimensions using Python. 

# Compare membrane filtration to floc/floc blanket/plate settler/sand filtration
Contact AguaClara alumni working for consulting firms to see they have any comparisons. 
See [Evaluation of ultrafiltration and conventional water treatment](https://umexpert.um.edu.my/file/publication/00003263_130342.pdf)
* 
# Compare available floc/clarification/porous media filtration sytems
see [Table 4-1 Comparison of Clarification Processes](http://documents.dps.ny.gov/public/Common/ViewDoc.aspx?DocRefId=%7B12F1C6AB-4F9E-4881-BF39-AC854D37DE11%7D) for a good start! Identify the advantages and disadvantages of the AguaClara treatment scheme relative to the other available technologies. Provide recommendations for how AguaClara technologies should be improved to enhance their competitive advantage.
