---
layout: project
title: Torque Wrench Analysis
description: 
technologies: 
image: 
---

## Overview



## Baseline Design

The baseline design was a torque wrench 16 in long, 0.45 in wide, 0.5 in long, and made of M42 Steel. It's Young's Modulus is 32 Msi, Poisson's ratio is 0.29, ultimate strength is 370 ksi, fracture toughness is 15 ksi in^0.5, and its fatigue stress for 10^5 cycles is 150 ksi. 

#### Hand Calculations

<iframe src="{{ '/assets/MAE3270_handcalcs.pdf' | relative_url }}"
        width="100%" height="600px" style="border: none;">
  <p>Your browser can't display this PDF.
  <a href="{{ '/assets/MAE3270_handcalcs.pdf' | relative_url }}">Download it here</a>.</p>
</iframe>

From these calculations, I made a MATLAB function, wrench_calcs.m, to compute them for me, and another, print_results.m, to print them to the console for me. Finally, I wrote a script, wrench_testing.m, to run the calculations for the baseline design, and any future designs. 

The results I got are as follows:

```console
Results for design iteration 1, M42 Steel:
Max stress: 35.56 ksi
Xo = 10.41, strength factor of safety. 
Xk = 1.06, fracture toughness factor of safety. Requirement not met.
Xs = 4.22, fatigue stress factor of safety. 
vp = 0.42, deflection at end. Requirement not met.
```

#### wrench_calcs.m

```Matlab
function results = wrench_calcs(T, L, h, b, a, E, sigma_fail, KIC, sigma_fatigue)

% Output: a vector of length 5: [Xo, Xk, Xs, vp, sig_max]

% Arguments:
% T is torque applied, lbf in
% L is the length of the wrench, in
% h is the width of the wrench, in
% b is the thickness, in
% a is the crack length, in
% E is the Young's Modulus, psi
% sigma_fail is the failure stress, psi
% KIC is the fracture toughness, psi sqrt(in)
% sigma_fatigue is the fatigue stress, psi

I = b * h^3 / 12; % Moment of inertia, in^4

sig_max = 0.5 * T * h / I; % max stress, psi
vp = T * L^2 / (3 * E * I); % in
Xo = sigma_fail / sig_max; % Strength factor of safety

Sg = 6 * T / (h^2 * b);
KI = 1.12 * Sg * sqrt(pi * a);
Xk = KIC / KI; % Fracture toughness factor of safety

Xs = sigma_fatigue / sig_max; % Fatigue stress factor of safety

results = [Xo, Xk, Xs, vp, sig_max];
end
```

#### print_results.m

```Matlab
function print_results(iteration, material, results, reqs)
% argument iteration is an int, the design iteration number
% argument material is a string, the material used
% argument results is a vector [Xo, Xk, Xs, vp, sig_max] of the real values
% argument reqs is a vector [Xo, Xk, Xs, vp] of the required values

reqs_met = results(1:4) >= reqs;
printed = strings(4);
printed(~reqs_met) = 'Requirement not met.';

fprintf('Results for design iteration %d, %s:\n', iteration, material)
fprintf('Max stress: %.2f ksi\n', results(5) / 1000);
fprintf('Xo = %.2f, strength factor of safety. %s\n', results(1), printed(1));
fprintf('Xk = %.2f, fracture toughness factor of safety. %s\n', results(2), printed(2));
fprintf('Xs = %.2f, fatigue stress factor of safety. %s\n', results(3), printed(3));
fprintf('vp = %.2f in, deflection at end. %s\n', results(4), printed(4));
end
```

#### wrench_testing.m

```Matlab
clear; clc; close;
% Design requirements
Xo = 2; % Required strength factor of safety
Xk = 2; % Required fracture toughness factor of safety
Xs = 1.5; % Required fatigue stress factor of safety
vp = 1; % Required deflection at the end, in
reqs = [Xo, Xk, Xs, vp]; 

T = 600; % Max torque, lbf in
a = 0.04; % Crack length, in

% Baseline dimensions and material
name = 'M42 Steel'; % material name
L = 16; % length from drive to where load applied (inches)
h = 0.45; % width
b = 0.5; % thickness
E = 32.E6; % Young's modulus (psi)
nu = 0.29; % Poisson's ratio
su = 370.E3; % tensile strength use yield or ultimate depending on material (psi)
KIC = 15.E3; % fracture toughness (psi sqrt(in))
sfatigue = 150.e3; % fatigue strength from Granta for 10^5 cycles, R = -1 (used roughly
rho = 0.29; % pound per cubic inch
cost = 6; % dollars per pound
recyclable = 'yes'; % look for check mark
fresh_water_resistance = 'acceptable'; % from database
machinability = 'average'; % machinability rating

M42_results = wrench_calcs(T, L, h, b, 0.04, E, su, KIC, sfatigue);
print_results(1, name, M42_results, reqs);
```

#### FEM Analysis of Baseline Design

An FEM analysis of this baseline design showed a large stress concentration around the drive. Maximum stress increased by a factor of nearly 2.75. The maximum stress outside the stress concentration was around 36 ksi, near the hand calculation prediction. The maximum deflection in the FEA was 0.47 in, slightly higher than the 0.42 in predicted by the hand calculations. 

![Overall stress]({{ "/assets/images/Ansys_overall_stress.png" | relative_url }}){: .inline-image-r style="width: 600px"}

![Stress concentration]({{ "/assets/images/Ansys_stress_concentrations.png" | relative_url }}){: .inline-image-r style="width: 600px"}

![Deformation]({{ "/assets/images/Ansys_deformation.png" | relative_url }}){: .inline-image-r style="width: 600px"}

![Graph of stress at edge]({{ "/assets/images/Ansys_graph_along_line.png" | relative_url }}){: .inline-image-r style="width: 600px"}

## Questions

1. How do the FEM and hand calculated maximum normal stresses compare? If they differ significantly, why?

The FEM max normal stress is a factor of 2.75 greater than the hand calculated normal stress. This is because the hand calculation only includes pure bending stress, and does not take into account the large stress concentration caused by the drive meeting the handle at a right angle. 

2. How do the FEM and hand calculated displacements compare? If they differ, why?

The displacements are more similar, but the FEM displacement is about 12% higher. This is a small enough difference to attribute to the fact that the hand calculation of Castigliano's theorem neglected shear stress, which will add up to produce some extra deflection.

## My Design

1. My Annotated CAD Design

![Deformation]({{ "/assets/images/Ansys_deformation.png" | relative_url }}){: .inline-image-f style="width: 800px"}

I thickened the torque wrench based on calculations I did in MATLAB, shown in the following section. The handle ended with dimensions of 0.5 in x 0.5 in. I also gave the drive a 0.1 in chamfer, and added a circular section around the drive to lessen stress concentrations. 

E = 9.72E6; % psi
sy = 78.5E3; % psi
KIC = 24E3; % psi sqrt(in)
sfatigue = 50E3; % psi

2. The material I ended up settling on was Aluminum 7055-T77511. This has a Young's Modulus of 9.72 Msi, a Poisonn's ratio of 0.323, a yield strength of 78.5 ksi, a fracture strength of 24 ksi sqrt(in), and a fatigue stress of 50 ksi. It has a density of 0.103 lb/in^3, and a cost of $470/ft^3. It has excellent fresh water durability and acceptable salt water durability. It is recyclable, and a machining speed of 210 sfm, which is fairly slow for aluminum. 

I updated the script wrench_testing.m to include all of my iterations. At first, I included only a graph of the two material indicies on each axis, and did not apply any limits, which steered me in the wrong direction. This is visible by the fact that iterations 3 - 8 in wrench_testing.m are all worse than the baseline design. However, I eventually enforced some limits based on what I had seen in these iterations, and got better results. I ended up settling on Aluminum 7055-T77511 with a handle of 0.5 in x 0.5 in. 

<iframe src="{{ '/assets/Material Selection.pdf' | relative_url }}"
        width="100%" height="600px" style="border: none;">
  <p>Your browser can't display this PDF.
  <a href="{{ '/assets/Material Selection.pdf' | relative_url }}">Download it here</a>.</p>
</iframe>

These were the calculations and limits I enforced in choosing a material in Granta. I got the following graph: 

![Granta]({{ "/assets/images/Granta_graph.png" | relative_url }}){: .inline-image-f style="width: 600px"}

I first checked the two Aluminum candiates since aluminum is a lightweight, inexpensive, and common material. 

My wrench_testing.m script:

```Matlab
clear; clc; close;
% Design requirements
Xo = 2; % Required strength factor of safety
Xk = 2; % Required fracture toughness factor of safety
Xs = 1.5; % Required fatigue stress factor of safety
vp = 1; % Required deflection at the end, in
reqs = [Xo, Xk, Xs, vp]; 

T = 600; % Max torque, lbf in
a = 0.04; % Crack length, in

% Baseline dimensions and material
name = 'M42 Steel'; % material name
L = 16; % length from drive to where load applied (inches)
h = 0.45; % width
b = 0.5; % thickness
E = 32.E6; % Young's modulus (psi)
nu = 0.29; % Poisson's ratio
su = 370.E3; % tensile strength use yield or ultimate depending on material (psi)
KIC = 15.E3; % fracture toughness (psi sqrt(in))
sfatigue = 150.e3; % fatigue strength from Granta for 10^5 cycles, R = -1 (used roughly
rho = 0.29; % pound per cubic inch
cost = 6; % dollars per pound
recyclable = 'yes'; % look for check mark
fresh_water_resistance = 'acceptable'; % from database
machinability = 'average'; % machinability rating

M42_results = wrench_calcs(T, L, h, b, 0.04, E, su, KIC, sfatigue);
print_results(1, name, M42_results, reqs);

% Second iteration - slightly lower width
name = 'M42 Steel'; % same material
% L, b, and all material properties are the same
h_thin = 0.35; % width
M42_thinner_results = wrench_calcs(T, L, h_thin, b, 0.04, E, su, KIC, sfatigue);
print_results(2, name, M42_thinner_results, reqs);

% 3rd iteration - same dimensions with AISI 308L annealed stainless steel
name = 'AISI 308L Annealed Stainless Steel';
E = 27.4E6; %psi
sy = 27.1E3; %psi
KIC = 149.0E3; %psi sqrt(in)
sfatigue = 47.0E3; %psi

AISI308L_results = wrench_calcs(T, L, h_thin, b, a, E, sy, KIC, sfatigue);
print_results(3, name, AISI308L_results, reqs);

% 4th iteration - same dimensions with AISI L2 tool steel tempered at 650C
name = 'AISI L2 Tool Steel Tempered at 650C';
E = 29.6E6; % psi
sy = 107E3; % psi
KIC = 35.6E3; % psi sqrt(in)
sfatigue = 49E3; % psi
L2_results = wrench_calcs(T, L, h_thin, b, a, E, sy, KIC, sfatigue);
print_results(4, name, L2_results, reqs);

% 5th iteration - same dimensions with AISI W1 tool steel water hardened 
name = 'AISI W1 Tool Steel Water Hardened';
E = 29.6E6; % psi
sy = 146E3; % psi
KIC = 29.5E3; % psi sqrt(in)
sfatigue = 70E3; % psi
W1_results = wrench_calcs(T, L, h_thin, b, a, E, sy, KIC, sfatigue);
print_results(5, name, W1_results, reqs);

% 6th iteration - same dimensions with ASTM CN-7M cast, water quenched
% stainless steel
name = 'ASTM CN-7M Cast, Water Quenched Stainless Steel';
E = 23.2E6; % psi
sy = 30.0E3; % psi
KIC = 128E3; % psi sqrt(in)
sfatigue = 40.5E3; % psi
CN7M_results = wrench_calcs(T, L, h_thin, b, a, E, sy, KIC, sfatigue);
print_results(6, name, CN7M_results, reqs);

% 7th iteration - slightly thicker wrench with ASTM CN-7M cast, water quenched
% stainless steel
name = 'ASTM CN-7M Cast, Water Quenched Stainless Steel';
h_thicker = 0.38; %in
CN7M_results = wrench_calcs(T, L, h_thicker, b, a, E, sy, KIC, sfatigue);
print_results(7, name, CN7M_results, reqs);

% 8th iteration - thinner dimensions with High alloy steel, Kovar, annealed
name = 'High Alloy Steel, Kovar, Annealed';
E = 19.6E6; % psi
sy = 50.0E3; % psi
KIC = 279E3; % psi sqrt(in)
sfatigue = 45.0E3; % psi
Kovar_results = wrench_calcs(T, L, h_thin, b, a, E, sy, KIC, sfatigue);
print_results(8, name, Kovar_results, reqs);

% 9th iteration - original dimensions with Al 7055 T77511
name = 'Aluminum 7055-T77511';
E = 9.72E6; % psi
sy = 78.5E3; % psi
KIC = 24E3; % psi sqrt(in)
sfatigue = 50E3; % psi
h = 0.45; % width
Al7055_results = wrench_calcs(T, L, h, b, a, E, sy, KIC, sfatigue);
print_results(9, name, Al7055_results, reqs);

% 10th iteration - original dimensions with Al 7049 T73
name = 'Aluminum 7055-T77511';
E = 10.2E6; % psi
sy = 55E3; % psi
KIC = 27.4E3; % psi sqrt(in)
sfatigue = 42E3; % psi
h = 0.45; % width
Al7055_results = wrench_calcs(T, L, h, b, a, E, sy, KIC, sfatigue);
print_results(10, name, Al7055_results, reqs);

% 11th iteration - Al 7055 T77511 slightly thicker
name = 'Aluminum 7055-T77511';
E = 9.72E6; % psi
sy = 78.5E3; % psi
KIC = 24E3; % psi sqrt(in)
sfatigue = 50E3; % psi
h = 0.50; % width
Al7055_thick_results = wrench_calcs(T, L, h, b, a, E, sy, KIC, sfatigue);
print_results(11, name, Al7055_thick_results, reqs);
```

The output: 

```console
Results for design iteration 1, M42 Steel:
Max stress: 35.56 ksi
Xo = 10.41, strength factor of safety. 
Xk = 1.06, fracture toughness factor of safety. Requirement not met.
Xs = 4.22, fatigue stress factor of safety. 
vp = 0.42 in, deflection at end. Requirement not met.


Results for design iteration 2, M42 Steel:
Max stress: 58.78 ksi
Xo = 6.30, strength factor of safety. 
Xk = 0.64, fracture toughness factor of safety. Requirement not met.
Xs = 2.55, fatigue stress factor of safety. 
vp = 0.90 in, deflection at end. Requirement not met.


Results for design iteration 3, AISI 308L Annealed Stainless Steel:
Max stress: 58.78 ksi
Xo = 0.46, strength factor of safety. Requirement not met.
Xk = 6.39, fracture toughness factor of safety. 
Xs = 0.80, fatigue stress factor of safety. Requirement not met.
vp = 1.05 in, deflection at end. 


Results for design iteration 4, AISI L2 Tool Steel Tempered at 650C:
Max stress: 58.78 ksi
Xo = 1.82, strength factor of safety. Requirement not met.
Xk = 1.53, fracture toughness factor of safety. Requirement not met.
Xs = 0.83, fatigue stress factor of safety. Requirement not met.
vp = 0.97 in, deflection at end. Requirement not met.


Results for design iteration 5, AISI W1 Tool Steel Water Hardened:
Max stress: 58.78 ksi
Xo = 2.48, strength factor of safety. 
Xk = 1.26, fracture toughness factor of safety. Requirement not met.
Xs = 1.19, fatigue stress factor of safety. Requirement not met.
vp = 0.97 in, deflection at end. Requirement not met.


Results for design iteration 6, ASTM CN-7M Cast, Water Quenched Stainless Steel:
Max stress: 58.78 ksi
Xo = 0.51, strength factor of safety. Requirement not met.
Xk = 5.49, fracture toughness factor of safety. 
Xs = 0.69, fatigue stress factor of safety. Requirement not met.
vp = 1.24 in, deflection at end. 


Results for design iteration 7, ASTM CN-7M Cast, Water Quenched Stainless Steel:
Max stress: 49.86 ksi
Xo = 0.60, strength factor of safety. Requirement not met.
Xk = 6.47, fracture toughness factor of safety. 
Xs = 0.81, fatigue stress factor of safety. Requirement not met.
vp = 0.97 in, deflection at end. Requirement not met.


Results for design iteration 8, High Alloy Steel, Kovar, Annealed:
Max stress: 58.78 ksi
Xo = 0.85, strength factor of safety. Requirement not met.
Xk = 11.96, fracture toughness factor of safety. 
Xs = 0.77, fatigue stress factor of safety. Requirement not met.
vp = 1.46 in, deflection at end. 


Results for design iteration 9, Aluminum 7055-T77511:
Max stress: 35.56 ksi
Xo = 2.21, strength factor of safety. 
Xk = 1.70, fracture toughness factor of safety. Requirement not met.
Xs = 1.41, fatigue stress factor of safety. Requirement not met.
vp = 1.39 in, deflection at end. 


Results for design iteration 10, Aluminum 7055-T77511:
Max stress: 35.56 ksi
Xo = 1.55, strength factor of safety. Requirement not met.
Xk = 1.94, fracture toughness factor of safety. Requirement not met.
Xs = 1.18, fatigue stress factor of safety. Requirement not met.
vp = 1.32 in, deflection at end. 


Results for design iteration 11, Aluminum 7055-T77511:
Max stress: 28.80 ksi
Xo = 2.73, strength factor of safety. 
Xk = 2.10, fracture toughness factor of safety. 
Xs = 1.74, fatigue stress factor of safety. 
vp = 1.01 in, deflection at end. 
```

3. 

![Boundary Conditions]({{ "/assets/images/Boundary conditions diagram.png" | relative_url }}){: .inline-image-f style="width: 600px"}

The geometry in ANSYS with the boundary conditions shown. 

4. Here is my contour plot of Von Mises stress in the wrench. Unfortunately, it is pretty clear that a stress singularity was created. 

![Von Mises Stress]({{ "/assets/images/Von Mises.png" | relative_url }}){: .inline-image-f style="width: 600px"}

![Stress Singularity]({{ "/assets/images/Stress singularity.png" | relative_url }}){: .inline-image-f style="width: 600px"}

When looking at the stress along the handle edge, we find a more reasonable max stress. This however, does not include results from the stress concentration outside of the singularity. 

![Von Mises along edge]({{ "/assets/images/Von Mises along edge.png" | relative_url }}){: .inline-image-f style="width: 600px"}

![Von Mises Graph]({{ "/assets/images/Von Mises Graph.png" | relative_url }}){: .inline-image-f style="width: 600px"}

5. The maximum Von Mises stress anywhere is 441 ksi, which is around 6 times greater than the yeild stress. This is caused by a stress singularity. The results from looking at the stress on the edge show a max stress of around 27 ksi, which is actually lower than the hand calculations predicted. This makes sense though, because the CAD model is wider at the location of expected highest stress, and the hand calculations do not take this into account. 

The maximum deflection of the FEM analysis is 1.02 in, just barely meeting the requirement. 

![Deflection]({{ "/assets/images/Deflection.png" | relative_url }}){: .inline-image-f style="width: 600px"}

6. The density of my material is 0.103 lb/in^3, and costs $470/ft^3, or $2.90/lb. It has excellent fresh water durability and acceptable salt water durability. It is recyclable, and a machining speed of 210 sfm, which is fairly slow for aluminum. 

The design has a volume of 4.388 in^3, and using its density its total weight is 0.452 lb, and it costs $12.73. 

## Reflection

1. Some other considerations that would need to be looked at in order to produce and manufacture and sell this torque wrench would be the amount of scrap material that would be used in manufacturing it, and the size and clunkiness, for lack of a better word, of using a torque wrench that is nearly a foot and a half long. 

2. I would need to become skilled enough with CNC machining to produce such a torque wrench, and learn how to display and or calibrate the value that it is used to measure. I would also need to learn about the effectiveness and error of FEA to be sure my FEM is a good model. 

3. The machine shop at Cornell would be a good spot outside of Google or AI to learn about how to manufacture such a part. ANSYS guidebooks would also be helpful for this. 

4. Lifelong learning is essential for engineers because engineers are constanly faced with new problems, and the techniques and tools they used to face old problems may not be applicable for the newer, more complicated ones. Engineering methods and technologies are constantly changing and being updated, and it is important to have an understanding of these to stay current and ready to face any challenge in the world of engineering. Finally, as the problems engineerings are trying to solve become more and more complex, those techniques used to face them must also become more complex, and lifelong learning is the only way to be able to take advantage of them. 