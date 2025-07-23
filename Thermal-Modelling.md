# Introduction
Table of Variables
| Name | Symbol | Value | Dependence |
| --- | --- | --- | --- |

## Modes of Heat Transfer
### Conduction

### Convection
it doesn't matter, it's space

### Radiation

## Sources of Heat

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

### Single Node Analysis
The simplest thermal model imagines the satellite is a single point that is orbiting Earth. The governing heat transfer equations are solved using lumped (average) properties. 

#### CSA Excel Satellite Heat Balance
The calculations in this [Satellite Heat Balance Example](https://docs.google.com/spreadsheets/d/1rL17uGBDoH8urTGbq78Zbs-9VXfnYiWn/edit?usp=drive_link&ouid=101879601836310354010&rtpof=true&sd=true) are meant to serve as an easy initial step to determine the worst case scenario temperature range the satellite will experience. It assumes steady state, and models the satellite as a single node.

##### Governing Equations
At steady state,

$$Q_{in} + P_{dis} - Q_{out} = mc\frac{dT}{dt} = 0$$

- $Q_{in}$ = heat in (J)
- $Q_{out}$ = heat out (J)
- $P_{dis}$ = power (heat) dissipated (J). This is the power the satellite uses, which all eventually turns into heat.
- $m$ = mass of the satellite
- $c$ = lumped specific heat capacity of the satellite (J/kg °C)
- $dT/dt$ = derivative of satellite temperature with respect to time

Rearranging the equation,

$Q_{out} = Q_{in} + P_{dis}$

$Q_{out} = Q_{net_IR_SC->Earth} + Q_{net_IR_SC->Space}$ (SC = spacecraft)

$Q_{in} = Q_{sun} + Q_{albedo}$

Substituting it in,

$Q_{net_IR_SC->Earth} + Q_{net_IR_SC->Space} = Q_{sun} + Q_{albedo} + P_{dis}$

Solving for the spacecraft temperature $T_SC$
$$T_{SC} = \sqrt[4]{\frac { Q_{sun} + Q_{Albedo} + P_{dis} + A_{SC->Earth}\cdot\bar\epsilon_{SC->Earth}\cdot\sigma\cdot T_{SC->Earth}^4 + A_{SC->Space}\cdot\bar\epsilon_{SC->Space}\cdot\sigma\cdot T_{Space}^4}{\sigma\cdot A_{SC->Earth}\cdot\bar\epsilon_{SC->Earth} + \sigma\cdot A_{SC->Space}\cdot\bar\epsilon_{SC->Space}}}$$

##### Spacecraft Physical Parameters
In this section, enter the size of your satellite. The spreadsheet will automatically calculate the areas of each face.








