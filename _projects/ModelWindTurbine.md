---
layout: project
title: Model Wind Turbine Blade
description: Short group presentation on an engine 
technologies: Matlab, Ansys Fluent
image: /assets/images/BladeCAD.png
---

## Project Overview & Design Process
Our team designed and modeled a wind turbine blade to maximize mechanical power generation and aerodynamic efficiency inside a constant-velocity wind tunnel while meeting strict geometric and safety limits. Constraints on the design included a 6-inch maximum blade span (finalized at 5.9 inches), compatibility with a standard hub adapter, a 2,000 RPM ceiling, and a 2.0 W torque-brake dissipation limit. To guide our design, we used an iterative MATLAB simulation to predict steady-state angular velocity, torque, power output, and structural factor of safety under combined aerodynamic and centrifugal loads. Based on these models, we selected a cambered NACA 4412 airfoil profile for its wide operating range and low-Reynolds-number lift performance, left the chord untapered to simplify Fusion 360 CAD lofting while maximizing blade surface area, and applied a continuous spanwise pitch twist to align the local angle of attack with the airfoil's optimal lift-to-drag ratio. 
## Testing Summary & Results
We evaluated the fabricated rotor in the wind tunnel across four steady wind speeds; 2.4 m/s, 3.0 m/s, 4.2 m/s, and 5.4 m/s. We incrementally swept through the applied torque brake load and recorded three equilibrium measurements of angular velocity, torque, and mechanical power at each operating point. The rotor operated safely below the 2,000 RPM limit in all trials and produced power curves that peaked just prior to aerodynamic stall. Maximum power scaled steeply with wind speed from 0.095 W at 2.4 m/s up to 1.7 W at 5.4 m/s, with overall rotor efficiency climbing from 27% to 42% of the theoretical Betz limit. 
## My Contributions
I was present for the designing and testing of the blade. Final design decisions were made as a group. Most of my time was spent in documentation and analysis of the results. 

Figures
**Figure 1 – CAD Model:**

![CAD]({{ "/assets/images/BladeCAD.png" | relative_url }}){: .block-image}

**Figure 2 – Power Curves:**

![powercurves]({{ "/assets/images/powercurves.png" | relative_url }}){: .block-image}
