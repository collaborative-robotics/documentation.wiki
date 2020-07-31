This Wiki page documents the dynamics parameters for dVRK and RAVEN-II surgical robot systems.

## dVRK




## RAVEN-II 

This is the RAVEN-II surgical robot system. Click [here](https://github.com/uw-biorobotics/raven2) to access the RAVEN source code GitHub page. For more information, visit the University of Washington Biotobotics Laboratory Webpage [here](http://brl.ee.washington.edu/category/surgical-robotics/raven/) and the Applied Dexterity company page [here](http://applieddexterity.com/). 

![raven_neuro_3](https://user-images.githubusercontent.com/19293744/83074692-9d8f8080-a040-11ea-8792-9d589833fb2c.png)



These are three links of the RAVEN-II robot system. The dynamics parameters for each of them are described below.

![raven_link1](https://user-images.githubusercontent.com/19293744/83076349-5bb40980-a043-11ea-9952-0fc421f35823.png)


### **Link1**:
- Coordinate system: Frame1
- Length = 0.8 (meters)
- Actual mass = 503.07     (grams)
- Calculated mass = 252.75 (grams)
- Volume = 211338.69       (cubic millimeters)
- Surface area = 179575.08 (square millimeters)<br/>

Principal axes of inertia (I) and principal moments of inertia (P) taken at the center of mass (C):

|dimension |principal axes of inertia (I)  |principal moments of inertia (P) |center of mass (C)|
|----------|-------------------------------|---------------------------------|------------------|
|x         |(-0.01, -0.78, -0.62)          |209633.75                        |6.91              |
|y         |(-0.04, -0.62, 0.78)           |1236881.98                       |98.69             |
|z         |(-1.00, 0.03, -0.02)           |1397685.57                       |-137.55           |
|(units)   |(millimeters)                  |(grams * square millimeters)     |(millimeters)     |	

Moments of inertia (L) taken at the center of mass and aligned with the output coordinate system:

|dimension |x                |y                |z              |
|----------|-----------------|-----------------|---------------|
|x         |Lxx = 1397316.09 |Lxy = 14485.94   |Lxz = 4164.24  |
|y         |Lyx = 14485.94   |Lyy = 607489.68  |Lyz = 500386.40|
|z         |Lzx = 4164.24    |Lzy = 500386.40  |Lzz = 839395.53|
|(units)   |(grams * square millimeters)       |               |	


Moments of inertia (I) taken at the output coordinate system:

|dimension |x                 |y                 |z                |
|----------|------------------|------------------|-----------------|
|x         |Ixx = 8641352.61  |Ixy = 186854.01   |Ixz = -236086.43 |
|y         |Iyx = 186854.01   |Iyy = 5401935.31  |Iyz = -2930733.77|
|z         |Izx = -236086.43  |Izy = -2930733.77 |Izz = 3313125.21 |
|(units)   |(grams * square millimeters)         |                 |



|dimension |x                 |y                 |z                |
|----------|------------------|------------------|-----------------|
|x         |Jxx = 17376080    |Jxy = 291149      |Jxz = -374467    |
|y         |Jyx = 291149      |Jyy = 11000340    |Jyz = -548255    |
|z         |Jzx = -374467     |Jzy = -5482855    |Jzz = 6498903    |
|(units)   |(grams * square millimeters *(1e-7)) |                 |

```diff
- text in red + text in green

! text in orange
still orange?
# text in gray
@@ text in purple (and bold)@@
```

### **Link2**:
One of the components requires updating. This may cause the mass properties calculation to be out of date

- Coordinate system: Frame2
- Actual mass = 750.34     (grams)
- Calculated mass = 650.18 (grams)
- Volume = 248900.36       (cubic millimeters)
- Surface area = 198525.62 (square millimeters)<br/>

Principal axes of inertia (I) and principal moments of inertia (P) taken at the center of mass (C):

|dimension |principal axes of inertia (I)  |principal moments of inertia (P) |center of mass (C)|
|----------|-------------------------------|---------------------------------|------------------|
|x         |(-0.04, -0.87, -0.50)          |1026255.53                       |-1.20             |
|y         |(-0.07, 0.50, -0.86)           |18427216.38                      |179.09            |
|z         |(1.00, 0.00, -0.08)            |19114564.30                      |-233.88           |
|(units)   |(millimeters)                  |(grams * square millimeters)     |(millimeters)     |	

Moments of inertia (L) taken at the center of mass and aligned with the output coordinate system:

|dimension |x                |y                |z              |
|----------|-----------------|-----------------|---------------|
|x         |Lxx = 19084791.25|Lxy = 578379.57  |Lxz = 387081.98|
|y         |Lyx = 578379.57  |Lyy = 5401187.68 |Lyz = 7526849.90|
|z         |Lzx = 387081.98  |Lzy = 7526849.90 |Lzz = 14082057.28|
|(units)   |(grams * square millimeters)       |               |	


Moments of inertia (I) taken at the output coordinate system:

|dimension |x                |y                |z                |
|----------|-----------------|-----------------|-----------------|
|x         |Ixx = 75504153.00|Ixy = 717927.88  |Ixz = 569320.40  |
|y         |Iyx = 717927.88  |Iyy = 40967267.11|Iyz = 34760711.79|
|z         |Izx = 569320.40  |Izy = 34760711.79|Izz = 34937207.20|
|(units)   |(grams * square millimeters)       |                 |


### **Link3**:
- Coordinate system: Frame3
- Actual mass = 406.58     (grams)
- Center of mass = (20.01, 0.19, 12.97) mm

Moments of inertia (I) taken at the output coordinate system:

|dimension |x              |y                 |z             |
|----------|---------------|------------------|--------------|
|x         |Ixx = 2908131  |Ixy = -1085       |Ixz = -66027  |
|y         |Iyx = -1085    |Iyy = 3009048     |Iyz = -8871   |
|z         |Izx = -66027   |Izy = -8871       |Izz = 355197  |
|(units)   |(grams * square millimeters)      |              |


### **Resources**:
The information above is the original RAVEN-II dynamics parameter dataset. Below are research applications that extend from the dataset and provide further insights into the RAVEN-II dynamics.

- Increasing Precision of the Raven-II Surgical Robot by Applying Cascade Control: Kim Schwaner et al. ([link here](https://ieeexplore.ieee.org/abstract/document/8664821))
- [AMBF simulator](https://github.com/WPI-AIM/ambf) - raven blender model: Adnan Munawar et al. ([link here](https://github.com/WPI-AIM/ambf/blob/master/ambf_models/descriptions/multi-bodies/robots/blender-raven2.yaml))
- [raven2_sim](https://github.com/UVA-DSA/raven2_sim) - a RAVEN-II simulator with no robotic software dependencies: 	
Homa Alemzadeh et al.

### **Authors**:

- Melody Su (yhsu83@uw.edu, msu@mtholyoke.edu)
- Andrew Lewis (alewi@uw.edu)
- Yangming Li (Yangming.Li@rit.edu)