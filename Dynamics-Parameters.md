<!--ts-->
   * [dVRK](#dvrk)
      * [Patient Side Manipulator (PSM) arm :](#patient-side-manipulator-psm-arm-)
         * [Link 1:](#link-1)
         * [Link 2:](#link-2)
         * [Link 3:](#link-3)
         * [Link 4:](#link-4)
         * [Link 5:](#link-5)
         * [Link 6:](#link-6)
         * [Link 7:](#link-7)
         * [Link 8:](#link-8)
      * [Master Tool Manipulator (MTM) arm :](#master-tool-manipulator-mtm-arm-)
         * [Link 1:](#link-1-1)
         * [Link 2:](#link-2-1)
         * [Link 3:](#link-3-1)
         * [Link 4:](#link-4-1)
         * [Link 5:](#link-5-1)
         * [Link 6:](#link-6-1)
         * [Link 7:](#link-7-1)
         * [Link 8:](#link-8-1)
         * [Link 9:](#link-9)
   * [RAVEN-II](#raven-ii)
      * [Arm](#arm)
         * [Link1:](#link1)
         * [Link2:](#link2)
         * [Link3:](#link3)
      * [Resources:](#resources)
      * [Authors:](#authors)

<!-- Added by: anton, at:  -->

<!--te-->

This Wiki page documents the dynamics parameters for dVRK and RAVEN-II surgical robot systems.

# dVRK
The dynamics parameters for the dVRK arms presented below are based on the work titled: A Convex Optimization-based Dynamic Model Identification Package for the da Vinci Research Kit. 
The code repository can be accessed using the following link: https://github.com/WPI-AIM/dvrk_dynamics_identification
## Patient Side Manipulator (PSM) arm :

### Link 1:
**Friction**: <br />
Coulomb friction(F<sub>c</sub>) = 0.050003<br />
Viscous friction(F<sub>v</sub>) = 0.0905326<br />
Offset friction(F<sub>o</sub>) = −0.3000027<br />
**mass(kg)**: 6.0667823<br />
**Center of Mass(m)**: [0.0006075, 0.0, 0.0121153]<br />
**Moments of inertia (kg.m<sup>2</sup>)** taken at the center of mass and aligned with the output coordinate system:<br />
**I<sub>xx</sub>**: 1.3183907  |  **I<sub>xy</sub>**: 0.0  |  **I<sub>xz</sub>**: 0.0  | **I<sub>yy</sub>**: 3.73⋅10<sup>−5</sup>  | **I<sub>yz</sub>**: 0.0  | **I<sub>zz</sub>**: 1.3183903<br />
***
### Link 2:
**Friction**: <br />
Coulomb friction(F<sub>c</sub>) = 0.0668202<br />
Viscous friction(F<sub>v</sub>) = 0.2180617<br />
Offset friction(F<sub>o</sub>) = 0.1419199<br />
**mass(kg)**: 10.0001371<br />
**Center of Mass(m)**: [0.0110856, 0.0195141, −0.0721861]<br />
**Moments of inertia (kg.m<sup>2</sup>)** taken at the center of mass and aligned with the output coordinate system:<br />
**I<sub>xx</sub>**: 0.0044209  |  **I<sub>xy</sub>**: 0.0090817  |  **I<sub>xz</sub>**: −0.0040484  | **I<sub>yy</sub>**: 0.0235898  | **I<sub>yz</sub>**: 0.0015899  | **I<sub>zz</sub>**: 0.0265699<br />
***
### Link 3:
**Friction**: <br />
Coulomb friction(F<sub>c</sub>) = 0.0<br />
Viscous friction(F<sub>v</sub>) = 0.0<br />
Offset friction(F<sub>o</sub>) = 0.0<br />
**mass(kg)**: 2.956747<br />
**Center of Mass(m)**: [−0.0173905, 0.1752131, −0.0199989]<br />
**Moments of inertia (kg.m<sup>2</sup>)** taken at the center of mass and aligned with the output coordinate system:<br />
**I<sub>xx</sub>**: 90.0948873  |  **I<sub>xy</sub>**: 2.4⋅10<sup>−5</sup>  |  **I<sub>xz</sub>**: 4⋅10<sup>−7</sup>  | **I<sub>yy</sub>**: 3.61⋅10<sup>−5</sup>  | **I<sub>yz</sub>**: 2.87⋅10<sup>−5</sup>  | **I<sub>zz</sub>**: 90.0948874
***
### Link 4:
**Friction**: <br />
Coulomb friction(F<sub>c</sub>) = 0.0<br />
Viscous friction(F<sub>v</sub>) = 0.0<br />
Offset friction(F<sub>o</sub>) = 0.0<br />
**mass(kg)**: 0.4796773<br />
**Center of Mass(m)**: [−0.0299994, 0.2978392, 0.030008]<br />
**Moments of inertia (kg.m<sup>2</sup>)** taken at the center of mass and aligned with the output coordinate system:<br />
**I<sub>xx</sub>**: 37.04596  |  **I<sub>xy</sub>**: 1.0⋅10<sup>−7</sup>  |  **I<sub>xz</sub>**: 0.0  | **I<sub>yy</sub>**: 3.69⋅10<sup>−5</sup>  | **I<sub>yz</sub>**: -2.0⋅10<sup>−7</sup>  | **I<sub>zz</sub>**: 37.04596
***
### Link 5:
**Friction**: <br />
Coulomb friction(F<sub>c</sub>) = 0.0<br />
Viscous friction(F<sub>v</sub>) = 0.0<br />
Offset friction(F<sub>o</sub>) = 0.0<br />
**mass(kg)**: 0.1000014<br />
**Center of Mass(m)**: [0.0293552, −7.0⋅10<sup>−7</sup>, −0.0500018]<br />
**Moments of inertia (kg.m<sup>2</sup>)** taken at the center of mass and aligned with the output coordinate system:<br />
**I<sub>xx</sub>**: 6.94⋅10<sup>−5</sup>  |  **I<sub>xy</sub>**: −3.59⋅10<sup>−5</sup>  |  **I<sub>xz</sub>**: −1.2⋅10<sup>−5</sup>  | **I<sub>yy</sub>**: 2.56⋅10<sup>−5</sup>  | **I<sub>yz</sub>**: -2.07⋅10<sup>−7</sup>  | **I<sub>zz</sub>**: 8.04⋅10<sup>−5</sup>
***
### Link 6:
**Friction**: <br />
Coulomb friction(F<sub>c</sub>) = 0.0<br />
Viscous friction(F<sub>v</sub>) = 0.0<br />
Offset friction(F<sub>o</sub>) = 0.0<br />
**mass(kg)**: 0.5000069<br />
**Center of Mass(m)**: [-0.02, 0.0455733, −0.1400001]<br />
**Moments of inertia (kg.m<sup>2</sup>)** taken at the center of mass and aligned with the output coordinate system:<br />
**I<sub>xx</sub>**: 6.96⋅10<sup>−5</sup>  |  **I<sub>xy</sub>**: −3.58⋅10<sup>−5</sup>  |  **I<sub>xz</sub>**: −1.19⋅10<sup>−5</sup>  | **I<sub>yy</sub>**: 2.61⋅10<sup>−5</sup>  | **I<sub>yz</sub>**: -2.06⋅10<sup>−7</sup>  | **I<sub>zz</sub>**: 8.04⋅10<sup>−5</sup>
***
### Link 7:
**Friction**: <br />
Coulomb friction(F<sub>c</sub>) = 0.4475953<br />
Viscous friction(F<sub>v</sub>) = 1.2035645<br />
Offset friction(F<sub>o</sub>) = 0.0038872<br />
**mass(kg)**: 0.3630268<br />
**Center of Mass(m)**: [−0.0199936, −0.0199883, 0.0995037]<br />
**Moments of inertia (kg.m<sup>2</sup>)** taken at the center of mass and aligned with the output coordinate system:<br />
**I<sub>xx</sub>**: 6.9⋅10<sup>−5</sup>  |  **I<sub>xy</sub>**: −3.58⋅10<sup>−5</sup>  |  **I<sub>xz</sub>**: −1.2⋅10<sup>−5</sup>  | **I<sub>yy</sub>**: 2.54⋅10<sup>−5</sup>  | **I<sub>yz</sub>**: -2.07⋅10<sup>−7</sup>  | **I<sub>zz</sub>**: 8.02⋅10<sup>−5</sup>
***
### Link 8:
**Friction**: <br />
Coulomb friction(F<sub>c</sub>) = 0.4475953<br />
Viscous friction(F<sub>v</sub>) = 1.2035645<br />
Offset friction(F<sub>o</sub>) = 0.0038872<br />
**mass(kg)**: 0.3499395<br />
**Center of Mass(m)**: [−0.018457, −0.0260167, −0.0994826]<br />
**Moments of inertia (kg.m<sup>2</sup>)** taken at the center of mass and aligned with the output coordinate system:<br />
**I<sub>xx</sub>**: 6.97⋅10<sup>−5</sup>  |  **I<sub>xy</sub>**: −3.6⋅10<sup>−5</sup>  |  **I<sub>xz</sub>**: −1.23⋅10<sup>−5</sup>  | **I<sub>yy</sub>**: 2.58⋅10<sup>−5</sup>  | **I<sub>yz</sub>**: -2.11⋅10<sup>−7</sup>  | **I<sub>zz</sub>**: 8.07⋅10<sup>−5</sup>
***

***
## Master Tool Manipulator (MTM) arm :
### Link 1:
**Friction**: <br />
Coulomb friction(F<sub>c</sub>) = 0.048851<br />
Viscous friction(F<sub>v</sub>) = 0.0490775<br />
Offset friction(F<sub>o</sub>) = −0.059371<br />
**mass(kg)**: 7.9205524<br />
**Center of Mass(m)**: [0.0, 0.0, 0.1475298]<br />
**Moments of inertia (kg.m<sup>2</sup>)** taken at the center of mass and aligned with the output coordinate system:<br />
**I<sub>xx</sub>**: 20.0328015  |  **I<sub>xy</sub>**: 0.0  |  **I<sub>xz</sub>**: 0.0  | **I<sub>yy</sub>**: 20.0328015  | **I<sub>yz</sub>**: 0.0  | **I<sub>zz</sub>**: -8.0⋅10<sup>-7</sup><br />
***
### Link 2:
**Friction**: <br />
Coulomb friction(F<sub>c</sub>) = 0.0317147<br />
Viscous friction(F<sub>v</sub>) = 0.0925067<br />
Offset friction(F<sub>o</sub>) = −0.3000007<br />
**mass(kg)**: 10.9839011<br />
**Center of Mass(m)**: [−0.0037064, −0.0011631, 0.0282467]<br />
**Moments of inertia (kg.m<sup>2</sup>)** taken at the center of mass and aligned with the output coordinate system:<br />
**I<sub>xx</sub>**: 0.0191505  |  **I<sub>xy</sub>**: −0.0029393  |  **I<sub>xz</sub>**: −0.0003536  | **I<sub>yy</sub>**: 0.0006272  | **I<sub>yz</sub>**: −0.0022588  | **I<sub>zz</sub>**: 0.0192754<br />
***
### Link 3:
**Friction**: <br />
Coulomb friction(F<sub>c</sub>) = 0.0018543<br />
Viscous friction(F<sub>v</sub>) = 0.0091921<br />
Offset friction(F<sub>o</sub>) = 0.0481495<br />
**mass(kg)**: 0.8122158<br />
**Center of Mass(m)**: [−0.1397595, −0.0300011, −0.030025]<br />
**Moments of inertia (kg.m<sup>2</sup>)** taken at the center of mass and aligned with the output coordinate system:<br />
**I<sub>xx</sub>**: 0.0071813  |  **I<sub>xy</sub>**: −0.0006232  |  **I<sub>xz</sub>**: 0.0117288  | **I<sub>yy</sub>**: 0.0261615  | **I<sub>yz</sub>**: 0.0003851  | **I<sub>zz</sub>**: 0.019021
***
### Link 4:
**Friction**: <br />
Coulomb friction(F<sub>c</sub>) = 0.0432045<br />
Viscous friction(F<sub>v</sub>) = 0.0619387<br />
Offset friction(F<sub>o</sub>) = −0.3000007<br />
**mass(kg)**: 10.0000001<br />
**Center of Mass(m)**: [0.0301125, −0.0033478, 0.0011687]<br />
**Moments of inertia (kg.m<sup>2</sup>)** taken at the center of mass and aligned with the output coordinate system:<br />
**I<sub>xx</sub>**: 0.0026841  |  **I<sub>xy</sub>**: −0.0002349  |  **I<sub>xz</sub>**: 0.004443  | **I<sub>yy</sub>**: 0.0098409  | **I<sub>yz</sub>**: 0.0001459  | **I<sub>zz</sub>**: 0.0071718
***
### Link 5:
**Friction**: <br />
Coulomb friction(F<sub>c</sub>) = 0.0018543<br />
Viscous friction(F<sub>v</sub>) = 0.0091921<br />
Offset friction(F<sub>o</sub>) = −0.0481495<br />
**mass(kg)**: 0.9964826<br />
**Center of Mass(m)**: [−0.0200044, 0.0199996, −0.0499997]<br />
**Moments of inertia (kg.m<sup>2</sup>)** taken at the center of mass and aligned with the output coordinate system:<br />
**I<sub>xx</sub>**: 0.0191021  |  **I<sub>xy</sub>**: −0.0029318  |  **I<sub>xz</sub>**: −0.0003526  | **I<sub>yy</sub>**: 0.0006262  | **I<sub>yz</sub>**: −0.002253  | **I<sub>zz</sub>**: 0.0192267
***
### Link 6:
**Friction**: <br />
Coulomb friction(F<sub>c</sub>) = 0.0287844<br />
Viscous friction(F<sub>v</sub>) = 0.0048418<br />
Offset friction(F<sub>o</sub>) = −0.1492096<br />
**mass(kg)**: 0.2077769<br />
**Center of Mass(m)**: [0.0006989, −0.0673588, −0.1500229]<br />
**Moments of inertia (kg.m<sup>2</sup>)** taken at the center of mass and aligned with the output coordinate system:<br />
**I<sub>xx</sub>**: 0.003407  |  **I<sub>xy</sub>**: −3.49⋅10<sup>−5</sup>  |  **I<sub>xz</sub>**: 0.000484  | **I<sub>yy</sub>**: 0.0032076  | **I<sub>yz</sub>**: 0.0011393  | **I<sub>zz</sub>**: −0.0002048
***
### Link 7:
**Friction**: <br />
Coulomb friction(F<sub>c</sub>) = 0.0069851<br />
Viscous friction(F<sub>v</sub>) = 0.0006978<br />
Offset friction(F<sub>o</sub>) = −0.0027382<br />
**mass(kg)**: 0.0659998<br />
**Center of Mass(m)**: [−0.0076644, −0.099978, −0.0924839]<br />
**Moments of inertia (kg.m<sup>2</sup>)** taken at the center of mass and aligned with the output coordinate system:<br />
**I<sub>xx</sub>**: −0.0005099  |  **I<sub>xy</sub>**: 0.0001881  |  **I<sub>xz</sub>**: 0.0001365  | **I<sub>yy</sub>**: −0.0003694  | **I<sub>yz</sub>**: 6.68⋅10<sup>−5</sup>  | **I<sub>zz</sub>**: −0.000479
***
### Link 8:
**Friction**: <br />
Coulomb friction(F<sub>c</sub>) = 0.0018971<br />
Viscous friction(F<sub>v</sub>) = 0.0022789<br />
Offset friction(F<sub>o</sub>) = 0.0045929<br />
**mass(kg)**: 0.0499978<br />
**Center of Mass(m)**: [0.0636551, 0.0028931, −0.0732851]<br />
**Moments of inertia (kg.m<sup>2</sup>)** taken at the center of mass and aligned with the output coordinate system:<br />
**I<sub>xx</sub>**: −0.0001555  |  **I<sub>xy</sub>**: −5.47⋅10<sup>−5</sup>  |  **I<sub>xz</sub>**: −0.000104  | **I<sub>yy</sub>**: −0.0002185  | **I<sub>yz</sub>**: −9.8⋅10<sup>−6</sup>  | **I<sub>zz</sub>**: 1.17⋅10<sup>−5</sup>
***
### Link 9:
**Friction**: <br />
Coulomb friction(F<sub>c</sub>) = 0.0018971<br />
Viscous friction(F<sub>v</sub>) = 0.0022789<br />
Offset friction(F<sub>o</sub>) = 0.0045929<br />
**mass(kg)**: 0.0499978<br />
**Center of Mass(m)**: [0.0636551, 0.0028931, −0.0732851]<br />
**Moments of inertia (kg.m<sup>2</sup>)** taken at the center of mass and aligned with the output coordinate system:<br />
**I<sub>xx</sub>**: −1.3⋅10<sup>-6</sup>  |  **I<sub>xy</sub>**: 8.4⋅10<sup>−6</sup>  |  **I<sub>xz</sub>**: −6.4⋅10<sup>-6</sup>  | **I<sub>yy</sub>**: −5.5⋅10<sup>-5</sup>  | **I<sub>yz</sub>**: −8.5⋅10<sup>−6</sup>  | **I<sub>zz</sub>**: -5.89⋅10<sup>−5</sup>
***

# RAVEN-II 

This is the RAVEN-II surgical robot system. Click [here](https://github.com/uw-biorobotics/raven2) to access the RAVEN source code GitHub page. For more information, visit the University of Washington Biotobotics Laboratory Webpage [here](http://brl.ee.washington.edu/category/surgical-robotics/raven/) and the Applied Dexterity company page [here](http://applieddexterity.com/). 

![raven_neuro_3](https://user-images.githubusercontent.com/19293744/83074692-9d8f8080-a040-11ea-8792-9d589833fb2c.png)


These are three links of the RAVEN-II robot system. The dynamics parameters for each of them are described below.

![raven_link1](https://user-images.githubusercontent.com/19293744/83076349-5bb40980-a043-11ea-9952-0fc421f35823.png)

## Arm

### Link1:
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


Inertia matrix (I) taken at the output coordinate system. Note that Ixx, Iyy, and Izz are the moments of inertia with respect to the x, y and z axis, which are always positive. The quantities Ixy, Ixz, Iyx, Iyz, Izx and Izy are products of inertia. They can be positive, negative, or zero. (Refer to page 2 of [5] for details)

|dimension |x                 |y                 |z                |
|----------|------------------|------------------|-----------------|
|x         |Ixx = 8641352.61  |Ixy = 186854.01   |Ixz = -236086.43 |
|y         |Iyx = 186854.01   |Iyy = 5401935.31  |Iyz = -2930733.77|
|z         |Izx = -236086.43  |Izy = -2930733.77 |Izz = 3313125.21 |
|(units)   |(grams * square millimeters)         |                 |


Below are additional parameters with variable names consistent with the dynamics equations in [4]. 
```diff
# Jm = 1e-3
# tr = 135.6566
# j_S_j = [5.51, -95.98, -137.81]'*0.001
# Tens0 = 10

# The Jacobian Matrix J that projects external force to the reference coordinates:
# |dimension |x                 |y                 |z                |
# |----------|------------------|------------------|-----------------|
# |x         |Jxx = 17376080    |Jxy = 291149      |Jxz = -374467    |
# |y         |Jyx = 291149      |Jyy = 11000340    |Jyz = -548255    |
# |z         |Jzx = -374467     |Jzy = -5482855    |Jzz = 6498903    |
# |(units)   |(grams * square millimeters *(1e-7)) |                 |

# Homing angle: q = pi/6
# Rotor inertia: 0.00001 (N.m)
# Cable stiffness: ke = 2.2e4 (N/m)
# Damping parameters: be = 9.5 (N.s/m)
# Capstan radius of motor: rm = 6e-3 (m)
# Capstan radius of link:  rl = (62.5+(1.19/2))*1e-3 (m)
# Coulomb friction coefficient for link: Fc = 0.01
# Viscous friction coefficient for link: Fv = 2.2e-3
# Coulomb friction coefficient for motor: Fmc = 9e-4
# Viscous friction coefficient for motor: Fmv = 5e-4
# Stribeck coefficient: stribeck_coeff = 100
# Joint limit max: qmax = pi/2 (rad)
# Joint limit min: qmin = 0 (rad)
# Link start Cartesian position: start = [0, 0, -1] (m)
# Link end Cartesian position: end = [0, -cos(15*pi/180), -sin(15*pi/180)] (m)
# Is prismatic? No.
```

### Link2:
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

Below are additional parameters with variable names consistent with the dynamics equations in [4]. 
```diff
# Jm = 1e-3
# tr = 121.5221
# j_S_j = [-2.34, -174, -226]'*0.001
# Tens0 = 10

# The Jacobian Matrix J that projects external force to the reference coordinates:
# |dimension |x                 |y                 |z                |
# |----------|------------------|------------------|-----------------|
# |x         |Jxx = 81578955    |Jxy = 772920      |Jxz = -762100    |
# |y         |Jyx = 772920      |Jyy = 44329717    |Jyz = 37973327   |
# |z         |Jzx = 7620100     |Jzy = 37973327    |Jzz = 37686468   |
# |(units)   |(grams * square millimeters *(1e-7)) |                 |

# Homing angle: q = pi/2
# Rotor inertia: 0.00001 (N.m)
# Cable stiffness: ke = 2.2e4 (N/m)
# Damping parameters: be = 9.5 (N.s/m)
# Capstan radius of motor: rm = 6e-3 (m)
# Capstan radius of link:  rl = (40.85+(1.19/2))*1e-3 (m)
# Coulomb friction coefficient for link: Fc = 0.01
# Viscous friction coefficient for link: Fv = 2.2e-3
# Coulomb friction coefficient for motor: Fmc = 9e-4
# Viscous friction coefficient for motor: Fmv = 5e-4
# Stribeck coefficient: stribeck_coeff = 100
# Joint limit max: qmax = 2.35619 (rad)
# Joint limit min: qmin = 0.78539 (rad)
# Link start Cartesian position: start = [0, 0, -1] (m)
# Link end Cartesian position: end = [0.7, 0, -1] (m)
# Is prismatic? No.
```

### Link3:
- Coordinate system: Frame3
- Actual mass = 406.58     (grams)
- Center of mass = (20.01, 0.19, 12.97) mm

Moments of inertia (I) taken at the output coordinate system. Again, refer to page 2 in [5] for explanations about the negative values for the off diagonal terms.

|dimension |x              |y                 |z             |
|----------|---------------|------------------|--------------|
|x         |Ixx = 2908131  |Ixy = -1085       |Ixz = -66027  |
|y         |Iyx = -1085    |Iyy = 3009048     |Iyz = -8871   |
|z         |Izx = -66027   |Izy = -8871       |Izz = 355197  |
|(units)   |(grams * square millimeters)      |              |


Below are additional parameters with variable names consistent with the dynamics equations in [4]. 
```diff
# Jm = 1e-3
# tr = 2158.6
# j_S_j = [-20.01,0.19,-12.97]'*0.001
# Tens0 = 10

# The Jacobian Matrix J that projects external force to the reference coordinates:
# |dimension |x                 |y                 |z                |
# |----------|------------------|------------------|-----------------|
# |x         |Jxx = 2908131     |Jxy = -1085       |Jxz = -66027     |
# |y         |Jyx = -1085       |Jyy = 3009048     |Jyz = -8871      |
# |z         |Jzx = -66027      |Jzy = -8871       |Jzz = 355197     |
# |(units)   |(grams * square millimeters *(1e-7)) |                 |

# Homing angle: q = -0.15
# Rotor inertia: 0.00001 (N.m)
# Cable stiffness: ke = 2.2e4 (N/m)
# Damping parameters: be = 9.5 (N.s/m)
# Capstan radius of motor: rm = 4.7e-3 (m)
# Capstan radius of link:  rl = 4.7e-3 (m)
# Coulomb friction coefficient for link: Fc = 0.01
# Viscous friction coefficient for link: Fv = 2.2e-3
# Coulomb friction coefficient for motor: Fmc = 9e-4
# Viscous friction coefficient for motor: Fmv = 5e-4
# Stribeck coefficient: stribeck_coeff = 0
# Joint limit max: qmax = 0.01 (rad)
# Joint limit min: qmin = -0.23 (rad)
# Link start Cartesian position: start = [0, 0, 0] (m)
# Link end Cartesian position: end = [0, 0, -0.6] (m)
# Is prismatic? Yes.
```

## Resources:

The information above is the original RAVEN-II dynamics parameter dataset. Below are research applications that extend from the dataset and provide further insights into the RAVEN-II dynamics.

[1] Increasing Precision of the Raven-II Surgical Robot by Applying Cascade Control: Kim Schwaner et al. ([link here](https://ieeexplore.ieee.org/abstract/document/8664821))

[2] [AMBF simulator](https://github.com/WPI-AIM/ambf) - raven blender model: Adnan Munawar et al. ([link here](https://github.com/WPI-AIM/ambf/blob/master/ambf_models/descriptions/multi-bodies/robots/blender-raven2.yaml))

[3] [raven2_sim](https://github.com/UVA-DSA/raven2_sim) - a RAVEN-II simulator with no robotic software dependencies: 	
Homa Alemzadeh et al.

[4] Dynamic modeling of cable driven elongated surgical instruments for sensorless grip force estimation: Yangming Li et al. ([link here](https://ieeexplore.ieee.org/abstract/document/7487605))

[5] 3D Rigid Body Dynamics: The Inertia Tensor ([link here](https://ocw.mit.edu/courses/aeronautics-and-astronautics/16-07-dynamics-fall-2009/lecture-notes/MIT16_07F09_Lec26.pdf))

## Authors:

- Melody Su (yhsu83@uw.edu, msu@mtholyoke.edu)
- Andrew Lewis (alewi@uw.edu)
- Yangming Li (Yangming.Li@rit.edu)
