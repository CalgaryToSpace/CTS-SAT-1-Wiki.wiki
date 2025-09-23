# Introduction
Table of Variables
| Name | Symbol | Value | Dependence |
| --- | --- | --- | --- |

## Modes of Heat Transfer
Heat is thermal energy in motion!

### Conduction
Heat is transferred via collisions between molecules. It occurs in the walls of the frame and between satellite components in direct contact.

Governed by Fourier's Law

### Convection
Heat is transferred via bulk movement of molecules (occurs in fluids). Does not occur in our application.

>it doesn't matter, there's no air in space --Pierre, 2021,2022,2023

### Radiation
Heat is transferred via electromagnetic waves! **Does not require a medium! This is the main way heat transfer occurs in Cubesats** 

#### Absorptivity and Emissivity
**Absorptivity**:

#### Beta Angle

## Sources of Heat
List standard values to set in analysis
### Solar radiation

### Albedo

### Infrared Radiation

### Power Dissipated

## Orbits

# Simulations

## Good Resources to get started

This [video lecture](https://www.youtube.com/watch?v=qpOO9asAaB8) offers a great introduction to thermal modelling of CubeSats.

These two slide decks ([part 1](https://drive.google.com/file/d/1uTpi7iZghv99SLXQUC6bu9ZJR8N-_K6b/view?usp=drive_link), [part 2](https://drive.google.com/file/d/1FRD-VQaaW7TzVN3rLJzDWb4usrMDDijL/view?usp=drive_link)) from the CSA also explain the basics of thermal modelling.

This [paper](https://drive.google.com/file/d/1twuTBqSiE6GL0xUs0PjB9duuvh3O7avE/view?usp=drive_link), although long, goes in-depth into a lot of the information in this guide.

## General Procedure
The goal of thermal analysis is to ensure that the temperature of the satellite remains within the operating temperature range of all the sensitive satellite components. Without the insulation of Earth’s atmosphere, the temperature of the satellite can vary wildly, depending on how much solar radiation it receives.

Thermal simulations range from simple models which are quick to solve, to complex models, which provide more precise data, but take longer to build and solve. It is recommended to start with the simplest possible model and work your way to more complex models, verifying your work along the way by ensuring the models provide similar results.

### Hot case and Cold case
Sometimes, to save time in analyses, only the minimum (cold case) and maximum (hot case) temperatures are determined. 

The hot case is the hottest temperature the satellite will ever experience in orbit. This happens when the input heat is the largest (usually when solar radiation is highest), and the satellite is dissipating the maximum amount of power.

The cold case is the coldest temperature the satellite will ever experience in orbit. This happens when the satellite is in eclipse (the satellite is in the sun's shadow, hiding behind Earth), or when the satellite is farthest from the sun, and the solar radiation is lowest (if there's no eclipse in the orbit). In this case, only infrared radiation and albedo can heat up the satellite. The power dissipated is set to the power dissipated while the satellite is on a "safety mode". However, in the CSA Excel Heat Balance described below, the power dissipated is set to 0, to get the worst case scenario value.

### Single Node Analysis
The simplest thermal model imagines the satellite is a single point that is orbiting Earth. The governing heat transfer equations are solved using lumped (average) properties. This essentially assumes that the satellite has a uniform temperature throughout.

### Multi Node Analysis
The next step is to add more and more nodes to your model, so that the temperature of different components can be calculated. This is important because the components used in the CubeSat have different operating temperature ranges. For example, the solar panels might be able to operate from -40°C to 85°C, but the batteries might only be able to operate between -10°C and 35°C. Thus, the lumped temperature of the satellite cannot be relied upon.

## CSA Excel Satellite Heat Balance
The calculations in this [Satellite Heat Balance Example](https://docs.google.com/spreadsheets/d/1rL17uGBDoH8urTGbq78Zbs-9VXfnYiWn/edit?usp=drive_link&ouid=101879601836310354010&rtpof=true&sd=true) are meant to serve as an easy initial step to determine the worst case scenario temperature range the satellite will experience. It assumes steady state, and models the satellite as a single node.

### Governing Equations
At steady state,

$$Q_{in} + P_{dis} - Q_{out} = mc\frac{dT}{dt} = 0$$

- $Q_{in}$ = heat in (J)
- $Q_{out}$ = heat out (J)
- $P_{dis}$ = power (heat) dissipated (J). This is the power the satellite uses, which all eventually turns into heat.
- $m$ = mass of the satellite
- $c$ = lumped specific heat capacity of the satellite ($\frac{J}{kg\cdot°C}$)
- $dT/dt$ = derivative of satellite temperature with respect to time

Rearranging the equation,

$Q_{out} = Q_{in} + P_{dis}$

$Q_{out} = Q_{net_IR_SC->Earth} + Q_{net_IR_SC->Space}$ (SC = spacecraft)

$Q_{in} = Q_{sun} + Q_{albedo}$

Substituting it in,

$Q_{net_IR_SC->Earth} + Q_{net_IR_SC->Space} = Q_{sun} + Q_{albedo} + P_{dis}$

Solving for the spacecraft temperature $T_{SC}$

$$T_{SC} = \sqrt[4]{\frac {Q_{sun} + Q_{Albedo} + P_{dis} + A_{SC->Earth}\cdot\bar\epsilon_{SC->Earth}\cdot\sigma\cdot T_{SC->Earth}^4 + A_{SC->Space}\cdot\bar\epsilon_{SC->Space}\cdot\sigma\cdot T_{Space}^4}{\sigma\cdot A_{SC->Earth}\cdot\bar\epsilon_{SC->Earth} + \sigma\cdot A_{SC->Space}\cdot\bar\epsilon_{SC->Space}}}$$

### Spacecraft Physical Parameters
In this section, enter the size of your satellite, solar panel area, and radiator area (if applicable). The spreadsheet will automatically calculate the areas of each face.

### Spacecraft Components Thermo-Optical Properties
Enter the absorptivities and emissivities of the radiators, solar panels, and frame.

### Spacecraft View Factors
The view factor is a scalar that represents the amount of radiation that is actually transferred between two objects that are not directly facing each other (like parallel plates). It is between 0 and 1.

The incident angle is defined as the angle between the solar vector and the normal vector from the satellite face and is dependent on the satellite's orbit. The value of the incident angle in the spreadsheet can be between 0 and 90, or "Shadowed", which means the satellite face receives no solar radiation at all, and the view factor is 0.

# TODO: Confirm how to enter incident angles wrt sun and earth
Seems like we just enter the highest possible solar radiation value but not sure

### Average Spacecraft Temperature
In the end, the spacecraft temperature is calculated using the equation derived in the governing equations section at the hot and cold cases. This serves as the widest possible temperature range the satellite can experience. All other analyses should yield temperatures that lie within this range.

## Princeton Cubesat MATLAB Toolbox
This is a library with many functions built for Cubesat analysis. For CTS-SAT-1, we did a simple thermal analysis with this as well as a very simple power simulation. In CTS-SAT-N, y'all gotta do better.

We met with Michael from Princeton and he gave us some really useful info. The recording on Google Drive is [here](https://drive.google.com/file/d/1gFz1ZCL0kli8hMsKmrWYjBuL3FmvTx5w/view?usp=drive_link).

### Example: Oneface_temp.m

```matlab
% Define constants and parameters
orbitalPeriod = 5400; % Time for one orbit in seconds (approx 90 minutes)
numOrbits = 365 * 24 * 60 * 60 / orbitalPeriod; % Number of orbits in a year
timeStep = 60; % Time step in seconds
numStepsPerOrbit = orbitalPeriod / timeStep; % Number of steps per orbit

% Initial conditions
t0 = 300; % Initial temperature in Kelvin
time = linspace(0, orbitalPeriod, numStepsPerOrbit); % Time vector for one orbit

% Data structure 'd'
d.mass = 1; % Total mass in kg
d.uSurface = [1; 0; 0]; % Surface unit vector (assuming x-axis surface)
d.alpha = 0.7; % Absorptivity
d.epsilon = 0.9; % Emissivity
d.area = 0.1; % Surface area in m^2
d.cP = 900; % Specific heat in J/(kg*K)
d.powerTotal = 10; % Internal power in W
d.k = 0.1; % Thermal conductivity in W/(m*K)

% Thermal flux 'p', this would change based on the face 
% Assuming baseplate (x-y plane) facing the sun
p = [100; 200; 150]; % Thermal flux in W/m^2

% Dimensions of the satellite
a = 0.1000; % x axis satellite dimension in meters
b = 0.1000; % y axis satellite dimension in meters
c = 0.1000; % z axis satellite dimension in meters (assumed)

% Adjust area based on the baseplate dimensions
d.area = a * b; % Baseplate area

% Storage for results
temperatures = zeros(numStepsPerOrbit, 1);

% Calculate temperature changes over one orbit
for i = 1:numStepsPerOrbit
    [tDot, ~] = RHSIsothermalCubeSat(t0, time(i), d, p);
    t0 = t0 + tDot * timeStep;
    temperatures(i) = t0;
end

% Plot temperature change over one orbit
figure;
plot(time / 60, temperatures); % Convert time to minutes for plotting
xlabel('Time (minutes)');
ylabel('Temperature (K)');
title('Temperature Change Over One Orbit');

% Extend to one year
annualTemperatures = zeros(numStepsPerOrbit, numOrbits);
annualTemperatures(:, 1) = temperatures;

for orbit = 2:numOrbits
    for i = 1:numStepsPerOrbit
        [tDot, ~] = RHSIsothermalCubeSat(t0, time(i), d, p);
        t0 = t0 + tDot * timeStep;
        annualTemperatures(i, orbit) = t0;
    end
end

% Average temperature of each face over a year
averageTemperature = mean(annualTemperatures(:));

% Display average temperature
fprintf('Average temperature over a year: %.2f K\n', averageTemperature);

% Plot temperature change over one year
figure;
plot((1:numOrbits) * orbitalPeriod / 60, annualTemperatures(:)); % Convert time to minutes for plotting
xlabel('Time (minutes)');
ylabel('Temperature (K)');
title('Temperature Change Over One Year');

```



