## **How do I learn python?**

There are tons of great resources online! Going through the “Learn the Basics” section on this website is a great place to start:
https://www.learnpython.org/

## **How do I use the aguaclara package?**

In Colab, you need to make sure to run the following command in order to “install” aguaclara on the cloud:

```
!pip install aguaclara
```

After this, you need to run a few import statements in order to answer all the questions you’ll be asked throughout the semester in your design challenges. Below are some common import statements:

```
from aguaclara.core.units import unit_registry as u
import aguaclara as ac
import numpy as np
import matplotlib.pyplot as plt
import math
import pandas as pd
```

## **How do I use a function in the aguaclara package?**

In general, you just need to add the prefix “ac” before the function you’d like to use. Similarly, if you’d like to use a function in one of the other packages, you need to add the prefix you used in the import statements above. Here are some examples:

```
ac.flow_pipe()
np.array()
plt.plot()
```

## **How do I find which function I need to use?**

Documentation for the functions can be found [here](https://aguaclara.github.io/aguaclara/index.html). Similarly, all the functions are actually defined [here](https://github.com/AguaClara/aguaclara/tree/master/aguaclara) if you'd like to look at the raw code. As for the other packages you may need to use, there is a lot of information online. If you google what you want to do, you can very easily find documentation on whatever you need.

<br/><br/>
**Any other general questions? Email cee_4520@cornell.edu and we’ll add them to this list! :)**
