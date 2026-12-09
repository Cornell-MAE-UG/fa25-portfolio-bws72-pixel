---
layout: project
title: Torque Wrench Analysis
description: 
technologies: 
image: 
---

## Overview



## Baseline Design

dimensions and such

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