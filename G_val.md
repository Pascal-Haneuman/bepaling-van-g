# Vrije val

## General

**Name : Nathan Dirks, Noah Rosenthal**  
**Title of the experiment: Determining gravity in Delft with a free falling object.**  
**Starting date: 1-12-26**  
**Expected enddate:1-12-26**   
**Goal of the experiment: Determine gravity in Delft.**  
**Research question: What is the magnitude of gravity in Delft.**    
**Goal of the experiment: To determine gravity in Delft within a 0.5% tolerence of the value found in the literature.**   
**Expectations or Hypothesis: It is expected that gravity would be 9.81200 $\pm$ 0.04906 ${ ms^{-2}}$.**  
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
Drop a metal sphere which is attached magneticly above a laser sensor with a second sensor at the bottom. Connected to which an arduino records the time of both lasers being disturbed. The height of the top laser sensor and the ball is to be varied from 1.00 $(m)$ to 2.00 $(m)$ with steps of 0.10 $(m)$ as well as additional measurements at 0.30 $(m)$, 0.50 $(m)$ and 0.75 $(m)$. Repeated measurements of 10 are taken at every height.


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
#Data processing and analysis:
#height formula: h = h_0 + v_0 * t + 0.5 * a * t^2, here we take h_0 = 0
def position(t, g):
    # Below we calculate the velocity the ball has when it comes in contact with the laser from the sensor or in other words our v_0
    # v = v_0 + a*t with v_0 = 0 (note: this v_0 is when the ball is released,
    #but this entire calculation is to determine v_0 for the setup which might be confusing)
    # we can rearange to get t = v/a, substituting this into the height formula and rearanging for v gives v = sqrt(2*a*h)
    v = np.sqrt(2*g*0.075) #Calculating initial velocity, the distance between laser and where the ball was dropped is 7.5 cm
    return v*t + g*t**2/2
```


```python
#Data processing and analysis:
#Curve_fit to determine g given by 'var[0]'
var, cov = curve_fit(position, time_fall, height, p0 = [9.81])
x_test = np.linspace(0.1,0.6,10000)
y_test = position(x_test, *var)
plt.plot(time_fall, height, 'r.', label = 'Raw data')
plt.plot(x_test, y_test, label = 'Curve fit')
plt.xlabel('$t$ (s)')
plt.ylabel('Height (m)')
plt.legend()
plt.show()
U_g = np.sqrt(np.diag(cov)) #Uncertainty in g
print(f'The experimental gravitational acceleration (g) is: {var[0]:.3f} \u00b1 {U_g[0]:.3f} m/s^2.')
```


```python
#Data processing and analysis:
#Residual plot
res_height = height - position(time_fall, var[0])
plt.plot(time_fall, res_height, 'r.', label = 'Residuals in height')
plt.xlabel('$t$ (s)')
plt.ylabel('Residuals in height (m)')
plt.legend()
plt.show()
```

```python
#Data processing and analysis:
#Estimation for air resistance
#Important note: The values used are estimations and do not give a completely accurate result, this is only used to analyse if the difference in
#the experimental value makes sense.
r_ball = 0.015 #we measured the radius of the ball to be 1.5 cm
A_ball = r_ball**2*np.pi #Surface area
v_average = np.sqrt(np.mean(height)*var*2) #calculating the average velocity using the average height, same formula as in the function for position.
#this is not 100% correct, but is again only for the estimation
C_d = 0.44 #Estimation for a smooth metal ball
air_density = 1.225 #Sea level air density
#Calculate
F_air = 0.5 * air_density * v_average**2 * C_d * A_ball #Formula for air resistance force
#F = m*a
m_ball = 0.111 #estimation for a metal ball of radius 1.5 cm. We used steel for this estimation but are not sure it is the material of the ball,
#110 grams does make sense however.
a_air = F_air/m_ball #Upward acceleration caused by air resistance
#Calculating relative uncertainties
U_r = 0.0015/r_ball #The measured radius we assume had a rough
U_m = 3*U_r #The uncertainty in mass is proportional to 3*U_r
U_air_density = 0.05/air_density #searched up
U_C_d = 0.03/C_d #searched up
U_A = 2*U_r #Same as for mass but 2d so 2*U_r
#square sum of everything except radius which is only used to calculate U_A
U_a_air = np.sqrt(U_m**2 + U_air_density**2 + U_C_d**2 + U_A**2)*a_air
#Total uncertainty for the new g
U_g_new = np.sqrt(U_a_air**2 + U_g**2)
print(U_g_new)
print(f'The acceleration caused by air resistance is: {a_air[0]:.3f} \u00b1 {U_a_air[0]:.2f} m/s^2.')
print(f'g plus the air resistance acceleration: {a_air[0]+var[0]:.3f} \u00b1 {U_g_new[0]:.2f} m/s^2.')
```

**Describing the pattern in the processed data:**  



```python
#Calculations of e.a. measurement uncertainties, and providing final answers.
# The given literature value for g is 9.812 m/s^2
diff_g = 9.812 - var[0] #difference in the experimental and accepted value
sigma = np.abs(diff_g / U_g) #how many times the uncertainty is the difference in values
if sigma <= 2:
    print('The values are consistent with eachother')
else:
    print('The values are inconsistent with eachother')
    print(f'The difference between the values is {sigma[0]:.1f} times the sum of uncertainties.')
#With the estimated air resistance which brings are g higher than the accepted value we expect the experimental value to not be consistent
#with it, seeing as the effect from the air is too strong to ignore compared to our uncertainties which are both quite small.
error = (diff_g / 9.812)*100 #how far away are we from the accepted value in %
print(f'the experimental (g) is {error:.2f}% off of the accepted value which is within our goal of 0.5%')
```

**Notes:**  

## Discussion
The results are within the desired accuracy, indicating that the experiment and model is sufficient for this research goal, and that the hypothesis still holds and gravity in Delft is indeed around 9.812 ${ms^{-2}}$ as substantiated by this experiment. However, it should be noted that the model is inherently inaccurate since it does not account for air resistance, this may explain why the difference between the experimental and literature values falls outside of the uncertainty of the experiment. An improvement would be to gather sufficient data of the experiment -such as the mass of the ball- to accurately model the air resistance.


## Conclusion



The results are within our desired accuracy, having a variance of 0.23% yet seeing as our variance falls outside of our uncertainty we must conclude that the model is incomplete and a new one must be produced.



## Additional notes, remarks, explanations, thoughts etc
Nothing to add here that is not already in the rest of the lab journal.


```python

```
