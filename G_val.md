# Vrije val
## General

**Name : Nathan Dirks**  
**Title of the experiment: Determining gravity in delft with a free falling object.**  
**Starting date: 1-12-26**  
**Expected enddate:1-12-26**  
**Partner: Noah Rosenthal**  
**Goal of the experiment: To determine gravity in Delft.**  
**Research question: What is the magnitude of gravity in Delft.**  
**Expectations or Hypothesis: It is expected that gravity would be about $9.812 m/s^2$.**  
**Desired accuracy: Accurate within 0.5% variance of the value in the literature.**  





```python
#import necessary libraries
import matplotlib.pyplot as plt
import numpy as np
import math
from scipy.optimize import curve_fit 
```

## Preparation
 


**Assignments:**  

**Method:**

**Theory:**  

Wanneer je een object laat vallen in vacuüm zal het object een beweging beschreven volgens:

$$ y(t) = y_0 + v_0t+\frac{gt^2}{2}$$

Door de valtijd voor verschillende hoogtes te bepalen, volgt uit bovenstaande vergelijking de waarde voor de zwaartekrachtsversnelling.

**Independent variable:**

* **Height $(m)$**
  
**Dependent variable:** 
* **Time $(s)$**
  
**Controlled variablen:**  
* **Mass $(m)$**
* **Diameter $(m)$**
  
**Measurement instruments \& Settings:**  
* **An arduino**
* **Two laser sensors**
* **Ruler**
* **Magnet**
  
**Procedure:** 
Vary the height of a metal sphere which is attached magneticly above a laser sensor with a second sensor at the bottom. Connected to which an arduino records the data of both lasers to later be analyzed. The height of the top laser sensor is to be varied from 1.00 $(m)$ to 2.00 $(m)$ with steps of 0.10 $(m)$. Repeated measurements are taken 5 times per step, including the initial and final values.

**Setup(drawing or picture):**

![testestesetesett](Photos/1796148621354.jpg   "asldfksaldfsad fasdf afds sad")
  
**Notes:**  
**About accuracy:**  


## Execution


```python
# Measurements: Explain the names of variables provide only raw data in np.arrays!
time_fall = np.array([345380,345424,345744,345368,345648,345376,345192,345456,345656,345480,
                      367888,367832,367940,368080,367840,368396,367856,367800,368300,367868,
                      386784,386748,386968,386808,386896,386744,386624,386880,386700,386712,
                      406472,405844,405632,405996,405848,405924,405908,406244,405780,406720,
                      423796,424584,423756,423712,423812,424036,423992,423836,423708,423560,
                      443960,444052,443864,443860,443764,443828,443888,443996,443808,443956,
                      461196,461324,461200,461200,461196,461468,461384,461172,461228,461992,
                      478884,478516,478336,478340,478952,478576,478392,478976,478384,478804,
                      495104,495564,495340,494900,494992,495088,495140,495544,494800,494792,
                      511108,510724,511136,510576,510548,510680,511020,512024,510640,510760,
                      526440,526376,526456,526416,526396,526444,525948,526220,526000,526584,
                      220096,220292,220244,220512,220044,220048,220024,220188,220164,220084,
                      288868,288732,289036,288648,288896,288664,288800,288960,288728,288684,
                      154788,154796,155072,155064,154924,154848,154940,155212,154800,155028
                      ])/1e6 #Time measured for the fall (s)
height = np.array([1,1,1,1,1,1,1,1,1,1,
                  1.1,1.1,1.1,1.1,1.1,1.1,1.1,1.1,1.1,1.1,
                  1.2,1.2,1.2,1.2,1.2,1.2,1.2,1.2,1.2,1.2,
                  1.3,1.3,1.3,1.3,1.3,1.3,1.3,1.3,1.3,1.3,
                  1.4,1.4,1.4,1.4,1.4,1.4,1.4,1.4,1.4,1.4,
                  1.5,1.5,1.5,1.5,1.5,1.5,1.5,1.5,1.5,1.5,
                  1.6,1.6,1.6,1.6,1.6,1.6,1.6,1.6,1.6,1.6,
                  1.7,1.7,1.7,1.7,1.7,1.7,1.7,1.7,1.7,1.7,
                  1.8,1.8,1.8,1.8,1.8,1.8,1.8,1.8,1.8,1.8,
                  1.9,1.9,1.9,1.9,1.9,1.9,1.9,1.9,1.9,1.9,
                  2,2,2,2,2,2,2,2,2,2,
                  0.5,0.5,0.5,0.5,0.5,0.5,0.5,0.5,0.5,0.5,
                  0.75,0.75,0.75,0.75,0.75,0.75,0.75,0.75,0.75,0.75,
                  0.3,0.3,0.3,0.3,0.3,0.3,0.3,0.3,0.3,0.3])  #The height that the mass was dropped from (m)
```

**Observations:**  
**Notes:**  

## Processing
**Description of processing of raw data into scientific evidence:**



```python
#Data processing and analysis:
def position(t, g):
    v = np.sqrt(2*g*0.075) #Calculating initial velocity, the distance between laser and where the ball was dropped is 7.5 cm
    return v*t + g*t**2/2
```


```python
#Data processing and analysis:
var, cov = curve_fit(position, time_fall, height, p0 = [9.81])
x_test = np.linspace(0.1,0.6,10000)
y_test = position(x_test, *var)
plt.plot(time_fall, height, 'r.', label = 'Raw data')
plt.plot(x_test, y_test, label = 'Curve fit')
plt.legend()
plt.show()
print(var,np.sqrt(np.diag(cov)))
```


```python
#Data processing and analysis:
```

**Describing the pattern in the processed data:**  



```python
#Calculations of e.a. measurement uncertainties, and providing final answers.

```

**Notes:**  

## Discussion



## Conclusion


```python

```


```python

```

## Additional notes, remarks, explanations, thoughts etc


