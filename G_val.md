# Vrije val

## General

**Name : Nathan Dirks**  
**Title of the experiment: Determining gravity in delft with a free falling object.**  
**Starting date: 1-12-26**  
**Expected enddate:1-12-26**  
**Partner: Noah Rosenthal**  
**Goal of the experiment: Determine gravity in Delft.**  
**Research question: What is the magnitude of gravity in Delft.**  
**Expectations or Hypothesis: It is expected that gravity would be about $9.812 m/s^2$.**  
**Desired accuracy: Accurate within 0.5% of the value in the literature.**  
**Goal of the experiment: To determine gravity in Delft.**  
**Research question: What is the magnitude of gravity in Delft.**  
**Expectations or Hypothesis: It is expected that gravity would be about $9.81200$ +/- $0.04906 { ms^{-2}}$.**  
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
Determine the gravitational acceleration in Delft within a $0.5$% margin of error.

**Method:**
A metal sphere was hung via an electro magnet over two lasers which reported the time interval between the two lasers being disturbed to a connected Arduino, at the same time the distance between the two lasers was measured with an attached ruler. The letting loose of the ball was repeated ten times before changing the height of the laser-magnet-ball setup, the letting loose of the ball was reapeated for each new height ten times. 

**Theory:**  

Wanneer je een object laat vallen in vacuüm zal het object een beweging beschreven volgens:

$$ y(t) = y_0 + v_0t+\frac{gt^2}{2}$$

Door de valtijd voor verschillende hoogtes te bepalen, volgt uit bovenstaande vergelijking de waarde voor de zwaartekrachtsversnelling.

**Independent variable:**

* **Height $(m)$**
  
**Dependent variable:** 
* **Time $(s)$**
  
**Independent variable:**

* **Height $(m)$**
  
**Dependent variable:** 
* **Time $(s)$**
  
**Controlled variablen:**  
* **Mass $(m)$**
* **Diameter $(m)$**
  
* **Mass $(m)$**
* **Diameter $(m)$**
  
**Measurement instruments \& Settings:**  
* **An arduino**
* **Two laser sensors**
* **Ruler**
* **Magnet**
  
**Procedure:** 
Drop a metal sphere which is attached magneticly above a laser sensor with a second sensor at the bottom. Connected to which an arduino records the time of both lasers. The height of the top laser sensor and the ball is to be varied from 0.30 $(m)$ to 2.00 $(m)$ with steps of ???????? $(m)$. Repeated measurements are taken 10 times per step, including the initial and final values.


**Setup(drawing or picture):**

```{figure} Figures/Frontal.jpg
:width: 70%
:heigt: 70%
:name: fig:Front

Front of the experimental setup, a sphere hanging from an electromagnet over two lasers that will measure the time interval and report it to the Arduino.
```

```{figure} Figures/Lateral.jpg
:width: 70%
:height: 70%
:name: fig:Lateral

Side of the experimental setup, a sphere hanging from an electromagnet over two lasers that will measure the time interval and report it to the Arduino, also pictured is the ruler to determine the distance traveled and the on/off mechanism for the electromagnet, not pictured is the sphere itself and the active part of the magnet.
```

```{figure} Figures/Massruler.jpg
:width: 70%
:height: 70%
:name: fig:Massruler

The metal sphere used in the experiment as well as a role of measuring tape used for callibration and measurements of the experimental setup itself aswel as the sphere.``  


## Execution

```python

```

**Observations:**  
**Notes:**  

## Processing
**Description of processing of raw data into scientific evidence:**

```python

```


```python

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
The results are within the desired accuracy, indicating that the experiment and model is sufficient for this research goal, and that the hypothesis still holds and gravity in Delft is indeed around 9.812 ${ms^{-2}}$ as substantiated by this experiment. However, it should be noted that the model is inherently inaccurate since it does not account for air resistance, this may explain why the difference between the experimental and literature values falls outside of the uncertainty of the experiment. An improvement would be to gather sufficient data of the experiment -such as the mass of the ball- to accurately model the air resistance.


## Conclusion



The results are within our desired accuracy, having a variance of 0.23% yet seeing as our variance falls outside of our uncertainty we must conclude that the model is incomplete and a new one must be produced.



## Additional notes, remarks, explanations, thoughts etc
Nothing to add here that is not already in the rest of the lab journal.

