# Vrije val
## General

**Name : Nathan Dirks**  
**Title of the experiment: Determining gravity in delft with a free falling object.**  
**Starting date: 1-12-26**  
**Expected enddate:1-12-26**  
**Partner: Noah Rosenthal**  
**Goal of the experiment: Determine gravity in Delft.**  
**Research question: What is the magnitude of gravity in Delft**  
**Expectations or Hypothesis: It is expected that gravity would be about $9.812 m/s^2$**  
**Desired accuracy: Accurate within 0.5% of the value in the literature**  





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
**Dependent variable:**  
**Controlled variablen:**  
**Measurement instruments \& Settings:**  
**Procedure:**  
**Setup(drawing or picture):**  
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
                      ])/1e6 #Time measured for the fall converted to seconds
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
                  0.3,0.3,0.3,0.3,0.3,0.3,0.3,0.3,0.3,0.3])  #The height we dropped the mass from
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



## Conclusion


```python

```


```python

```

## Additional notes, remarks, explanations, thoughts etc



```python

```
