<!--ts-->
   * [dVRK](#dvrk)
      * [Patient Side Manipulator (PSM) arm :](#patient-side-manipulator-psm-arm-)
         * [<strong>Link 1</strong>:](#link-1)
         * [<strong>Link 2</strong>:](#link-2)
         * [<strong>Link 3</strong>:](#link-3)
         * [<strong>Link 4</strong>:](#link-4)
         * [<strong>Link 5</strong>:](#link-5)
         * [<strong>Link 6</strong>:](#link-6)
         * [<strong>Link 7</strong>:](#link-7)
         * [<strong>Link 8</strong>:](#link-8)
      * [Master Tool Manipulator (MTM) arm :](#master-tool-manipulator-mtm-arm-)
         * [<strong>Link 1</strong>:](#link-1-1)
         * [<strong>Link 2</strong>:](#link-2-1)
         * [<strong>Link 3</strong>:](#link-3-1)
         * [<strong>Link 4</strong>:](#link-4-1)
         * [<strong>Link 5</strong>:](#link-5-1)
         * [<strong>Link 6</strong>:](#link-6-1)
         * [<strong>Link 7</strong>:](#link-7-1)
         * [<strong>Link 8</strong>:](#link-8-1)
         * [<strong>Link 9</strong>:](#link-9)
   * [RAVEN-II](#raven-ii)
         * [<strong>Link1</strong>:](#link1)
         * [<strong>Link2</strong>:](#link2)
         * [<strong>Link3</strong>:](#link3)
         * [<strong>Resources</strong>:](#resources)
         * [<strong>Authors</strong>:](#authors)

<!-- Added by: anton, at:  -->

<!--te-->

This Wiki page documents the dynamics parameters for dVRK and RAVEN-II surgical robot systems.

# dVRK

## Patient Side Manipulator (PSM) arm :

### **Link 1**:
**Friction**: <br />
Coulomb friction(F<sub>c</sub>) = 0.050003<br />
Viscous friction(F<sub>v</sub>) = 0.0905326<br />
Offset friction(F<sub>o</sub>) = −0.3000027<br />
**mass(kg)**: 6.0667823<br />
**Center of Mass**: [0.0006075, 0.0, 0.0121153]<br />
**Moments of inertia (I)** taken at the center of mass and aligned with the output coordinate system:<br />
**I<sub>xx</sub>**: 1.3183907  |  **I<sub>xy</sub>**: 0.0  |  **I<sub>xz</sub>**: 0.0  | **I<sub>yy</sub>**: 3.73⋅10<sup>−5</sup>  | **I<sub>yz</sub>**: 0.0  | **I<sub>zz</sub>**: 1.3183903<br />
***
### **Link 2**:
**Friction**: <br />
Coulomb friction(F<sub>c</sub>) = 0.0668202<br />
Viscous friction(F<sub>v</sub>) = 0.2180617<br />
Offset friction(F<sub>o</sub>) = 0.1419199<br />
**mass(kg)**: 10.0001371<br />
**Center of Mass**: [0.0110856, 0.0195141, −0.0721861]<br />
**Moments of inertia (I)** taken at the center of mass and aligned with the output coordinate system:<br />
**I<sub>xx</sub>**: 0.0044209  |  **I<sub>xy</sub>**: 0.0090817  |  **I<sub>xz</sub>**: −0.0040484  | **I<sub>yy</sub>**: 0.0235898  | **I<sub>yz</sub>**: 0.0015899  | **I<sub>zz</sub>**: 0.0265699<br />
***
### **Link 3**:
**Friction**: <br />
Coulomb friction(F<sub>c</sub>) = 0.0<br />
Viscous friction(F<sub>v</sub>) = 0.0<br />
Offset friction(F<sub>o</sub>) = 0.0<br />
**mass(kg)**: 2.956747<br />
**Center of Mass**: [−0.0173905, 0.1752131, −0.0199989]<br />
**Moments of inertia (I)** taken at the center of mass and aligned with the output coordinate system:<br />
**I<sub>xx</sub>**: 90.0948873  |  **I<sub>xy</sub>**: 2.4⋅10<sup>−5</sup>  |  **I<sub>xz</sub>**: 4⋅10<sup>−7</sup>  | **I<sub>yy</sub>**: 3.61⋅10<sup>−5</sup>  | **I<sub>yz</sub>**: 2.87⋅10<sup>−5</sup>  | **I<sub>zz</sub>**: 90.0948874
***
### **Link 4**:
**Friction**: <br />
Coulomb friction(F<sub>c</sub>) = 0.0<br />
Viscous friction(F<sub>v</sub>) = 0.0<br />
Offset friction(F<sub>o</sub>) = 0.0<br />
**mass(kg)**: 0.4796773<br />
**Center of Mass**: [−0.0299994, 0.2978392, 0.030008]<br />
**Moments of inertia (I)** taken at the center of mass and aligned with the output coordinate system:<br />
**I<sub>xx</sub>**: 37.04596  |  **I<sub>xy</sub>**: 1.0⋅10<sup>−7</sup>  |  **I<sub>xz</sub>**: 0.0  | **I<sub>yy</sub>**: 3.69⋅10<sup>−5</sup>  | **I<sub>yz</sub>**: -2.0⋅10<sup>−7</sup>  | **I<sub>zz</sub>**: 37.04596
***
### **Link 5**:
**Friction**: <br />
Coulomb friction(F<sub>c</sub>) = 0.0<br />
Viscous friction(F<sub>v</sub>) = 0.0<br />
Offset friction(F<sub>o</sub>) = 0.0<br />
**mass(kg)**: 0.1000014<br />
**Center of Mass**: [0.0293552, −7.0⋅10<sup>−7</sup>, −0.0500018]<br />
**Moments of inertia (I)** taken at the center of mass and aligned with the output coordinate system:<br />
**I<sub>xx</sub>**: 6.94⋅10<sup>−5</sup>  |  **I<sub>xy</sub>**: −3.59⋅10<sup>−5</sup>  |  **I<sub>xz</sub>**: −1.2⋅10<sup>−5</sup>  | **I<sub>yy</sub>**: 2.56⋅10<sup>−5</sup>  | **I<sub>yz</sub>**: -2.07⋅10<sup>−7</sup>  | **I<sub>zz</sub>**: 8.04⋅10<sup>−5</sup>
***
### **Link 6**:
**Friction**: <br />
Coulomb friction(F<sub>c</sub>) = 0.0<br />
Viscous friction(F<sub>v</sub>) = 0.0<br />
Offset friction(F<sub>o</sub>) = 0.0<br />
**mass(kg)**: 0.5000069<br />
**Center of Mass**: [-0.02, 0.0455733, −0.1400001]<br />
**Moments of inertia (I)** taken at the center of mass and aligned with the output coordinate system:<br />
**I<sub>xx</sub>**: 6.96⋅10<sup>−5</sup>  |  **I<sub>xy</sub>**: −3.58⋅10<sup>−5</sup>  |  **I<sub>xz</sub>**: −1.19⋅10<sup>−5</sup>  | **I<sub>yy</sub>**: 2.61⋅10<sup>−5</sup>  | **I<sub>yz</sub>**: -2.06⋅10<sup>−7</sup>  | **I<sub>zz</sub>**: 8.04⋅10<sup>−5</sup>
***
### **Link 7**:
**Friction**: <br />
Coulomb friction(F<sub>c</sub>) = 0.4475953<br />
Viscous friction(F<sub>v</sub>) = 1.2035645<br />
Offset friction(F<sub>o</sub>) = 0.0038872<br />
**mass(kg)**: 0.3630268<br />
**Center of Mass**: [−0.0199936, −0.0199883, 0.0995037]<br />
**Moments of inertia (I)** taken at the center of mass and aligned with the output coordinate system:<br />
**I<sub>xx</sub>**: 6.9⋅10<sup>−5</sup>  |  **I<sub>xy</sub>**: −3.58⋅10<sup>−5</sup>  |  **I<sub>xz</sub>**: −1.2⋅10<sup>−5</sup>  | **I<sub>yy</sub>**: 2.54⋅10<sup>−5</sup>  | **I<sub>yz</sub>**: -2.07⋅10<sup>−7</sup>  | **I<sub>zz</sub>**: 8.02⋅10<sup>−5</sup>
***
### **Link 8**:
**Friction**: <br />
Coulomb friction(F<sub>c</sub>) = 0.4475953<br />
Viscous friction(F<sub>v</sub>) = 1.2035645<br />
Offset friction(F<sub>o</sub>) = 0.0038872<br />
**mass(kg)**: 0.3499395<br />
**Center of Mass**: [−0.018457, −0.0260167, −0.0994826]<br />
**Moments of inertia (I)** taken at the center of mass and aligned with the output coordinate system:<br />
**I<sub>xx</sub>**: 6.97⋅10<sup>−5</sup>  |  **I<sub>xy</sub>**: −3.6⋅10<sup>−5</sup>  |  **I<sub>xz</sub>**: −1.23⋅10<sup>−5</sup>  | **I<sub>yy</sub>**: 2.58⋅10<sup>−5</sup>  | **I<sub>yz</sub>**: -2.11⋅10<sup>−7</sup>  | **I<sub>zz</sub>**: 8.07⋅10<sup>−5</sup>
***

***
## Master Tool Manipulator (MTM) arm :
### **Link 1**:
**Friction**: <br />
Coulomb friction(F<sub>c</sub>) = 0.048851<br />
Viscous friction(F<sub>v</sub>) = 0.0490775<br />
Offset friction(F<sub>o</sub>) = −0.059371<br />
**mass(kg)**: 7.9205524<br />
**Center of Mass**: [0.0, 0.0, 0.1475298]<br />
**Moments of inertia (I)** taken at the center of mass and aligned with the output coordinate system:<br />
**I<sub>xx</sub>**: 20.0328015  |  **I<sub>xy</sub>**: 0.0  |  **I<sub>xz</sub>**: 0.0  | **I<sub>yy</sub>**: 20.0328015  | **I<sub>yz</sub>**: 0.0  | **I<sub>zz</sub>**: -8.0⋅10<sup>-7</sup><br />
***
### **Link 2**:
**Friction**: <br />
Coulomb friction(F<sub>c</sub>) = 0.0317147<br />
Viscous friction(F<sub>v</sub>) = 0.0925067<br />
Offset friction(F<sub>o</sub>) = −0.3000007<br />
**mass(kg)**: 10.9839011<br />
**Center of Mass**: [−0.0037064, −0.0011631, 0.0282467]<br />
**Moments of inertia (I)** taken at the center of mass and aligned with the output coordinate system:<br />
**I<sub>xx</sub>**: 0.0191505  |  **I<sub>xy</sub>**: −0.0029393  |  **I<sub>xz</sub>**: −0.0003536  | **I<sub>yy</sub>**: 0.0006272  | **I<sub>yz</sub>**: −0.0022588  | **I<sub>zz</sub>**: 0.0192754<br />
***
### **Link 3**:
**Friction**: <br />
Coulomb friction(F<sub>c</sub>) = 0.0018543<br />
Viscous friction(F<sub>v</sub>) = 0.0091921<br />
Offset friction(F<sub>o</sub>) = 0.0481495<br />
**mass(kg)**: 0.8122158<br />
**Center of Mass**: [−0.1397595, −0.0300011, −0.030025]<br />
**Moments of inertia (I)** taken at the center of mass and aligned with the output coordinate system:<br />
**I<sub>xx</sub>**: 0.0071813  |  **I<sub>xy</sub>**: −0.0006232  |  **I<sub>xz</sub>**: 0.0117288  | **I<sub>yy</sub>**: 0.0261615  | **I<sub>yz</sub>**: 0.0003851  | **I<sub>zz</sub>**: 0.019021
***
### **Link 4**:
**Friction**: <br />
Coulomb friction(F<sub>c</sub>) = 0.0432045<br />
Viscous friction(F<sub>v</sub>) = 0.0619387<br />
Offset friction(F<sub>o</sub>) = −0.3000007<br />
**mass(kg)**: 10.0000001<br />
**Center of Mass**: [0.0301125, −0.0033478, 0.0011687]<br />
**Moments of inertia (I)** taken at the center of mass and aligned with the output coordinate system:<br />
**I<sub>xx</sub>**: 0.0026841  |  **I<sub>xy</sub>**: −0.0002349  |  **I<sub>xz</sub>**: 0.004443  | **I<sub>yy</sub>**: 0.0098409  | **I<sub>yz</sub>**: 0.0001459  | **I<sub>zz</sub>**: 0.0071718
***
### **Link 5**:
**Friction**: <br />
Coulomb friction(F<sub>c</sub>) = 0.0018543<br />
Viscous friction(F<sub>v</sub>) = 0.0091921<br />
Offset friction(F<sub>o</sub>) = −0.0481495<br />
**mass(kg)**: 0.9964826<br />
**Center of Mass**: [−0.0200044, 0.0199996, −0.0499997]<br />
**Moments of inertia (I)** taken at the center of mass and aligned with the output coordinate system:<br />
**I<sub>xx</sub>**: 0.0191021  |  **I<sub>xy</sub>**: −0.0029318  |  **I<sub>xz</sub>**: −0.0003526  | **I<sub>yy</sub>**: 0.0006262  | **I<sub>yz</sub>**: −0.002253  | **I<sub>zz</sub>**: 0.0192267
***
### **Link 6**:
**Friction**: <br />
Coulomb friction(F<sub>c</sub>) = 0.0287844<br />
Viscous friction(F<sub>v</sub>) = 0.0048418<br />
Offset friction(F<sub>o</sub>) = −0.1492096<br />
**mass(kg)**: 0.2077769<br />
**Center of Mass**: [0.0006989, −0.0673588, −0.1500229]<br />
**Moments of inertia (I)** taken at the center of mass and aligned with the output coordinate system:<br />
**I<sub>xx</sub>**: 0.003407  |  **I<sub>xy</sub>**: −3.49⋅10<sup>−5</sup>  |  **I<sub>xz</sub>**: 0.000484  | **I<sub>yy</sub>**: 0.0032076  | **I<sub>yz</sub>**: 0.0011393  | **I<sub>zz</sub>**: −0.0002048
***
### **Link 7**:
**Friction**: <br />
Coulomb friction(F<sub>c</sub>) = 0.0069851<br />
Viscous friction(F<sub>v</sub>) = 0.0006978<br />
 **Resources**:
The information above is the original RAVEN-II dynamics parameter dataset. Below are research applications that extend from the dataset and provide further insights into the RAVEN-II dynamics.

[1] Increasing Precision of the Raven-II Surgical Robot by Applying Cascade Control: Kim Schwaner et al. ([link here](https://ieeexplore.ieee.org/abstract/document/8664821))

[2] [AMBF simulator](https://github.com/WPI-AIM/ambf) - raven blender model: Adnan Munawar et al. ([link here](https://github.com/WPI-AIM/ambf/blob/master/ambf_models/descriptions/multi-bodies/robots/blender-raven2.yaml))

[3] [raven2_sim](https://github.com/UVA-DSA/raven2_sim) - a RAVEN-II simulator with no robotic software dependencies: 	
Homa Alemzadeh et al.

[4] Dynamic modeling of cable driven elongated surgical instruments for sensorless grip force estimation: Yangming Li et al. ([link here](https://ieeexplore.ieee.org/abstract/document/7487605))

[5] 3D Rigid Body Dynamics: The Inertia Tensor ([link here](https://ocw.mit.edu/courses/aeronautics-and-astronautics/16-07-dynamics-fall-2009/lecture-notes/MIT16_07F09_Lec26.pdf))

## **Authors**:

- Melody Su (yhsu83@uw.edu, msu@mtholyoke.edu)
- Andrew Lewis (alewi@uw.edu)
- Yangming Li (Yangming.Li@rit.edu)
