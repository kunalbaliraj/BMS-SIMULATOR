# BMS-SIMULATOR
Interactive BMS simulator: coulomb counting vs EKF SoC estimation, passive cell balancing, and latching protection (overvoltage, overheat, overcurrent). Single HTML file.

# BMS Simulator: SoC Estimation, Cell Balancing and Protection

An interactive, browser-based Battery Management System (BMS) demo for learning and teaching. Single HTML file, no build step.

**Live demo:** https://kunalbaliraj.github.io/BMS-SIMULATOR/

## Credit

Inspired by Mihir Patel's [bms-soc-estimation](https://github.com/Mihir-Patel-64/bms-soc-estimation) (SoC estimation with coulomb counting vs. an Extended Kalman Filter). I rebuilt the page from scratch and extended it. See the original project for the full write-up and the NASA Randomized Battery Usage dataset fit.

## What it shows

### 1. State of charge: coulomb counting vs. EKF
- One current sensor feeds both estimators. A bias slider (0 to 300 mA) injects sensor offset.
- Both estimators start from a wrong initial guess (92% vs. true 100%).
- Coulomb counting never recovers from the initial error and drifts with the bias. The scalar EKF uses terminal voltage and the OCV curve to converge.
- A zoomed error plot (percentage points) makes the difference visible.

### 2. 4S pack: passive balancing
- Four cells with different starting SoC (60 / 50 / 45 / 20 %).
- Balancing OFF: charging stops as soon as the fullest cell reaches 100%, so usable pack charge is limited by the weakest cell.
- Balancing ON: full cells bleed through a resistor (shown with temperature) while the others keep charging.
- Charge-rate slider, per-cell voltage, and a "lost to imbalance" readout.

### 3. Protection
- A battery on a charger, with a socket and plug animation.
- Sliders for cell voltage, temperature and current. Trip limits: 4.25 V, 60 C, 12 A. Recovery band: 4.15 V, 50 C, 8 A (hysteresis).
- Charging power (V x I) sets the charging speed, and the battery fills over time.
- Simple thermal model: heating grows with I^2 and with voltage above 4.05 V, with slow cooling. Staying near the limits trips overheat protection.
- On a fault the contactor opens, the plug is pulled out of the socket, and the fault latches until the reading is back inside the recovery band.
- Live graph (% of trip limit) and a fault log.

## What I added beyond the original
- Battery and pack visuals with charging animation
- Cell balancing demo with bleed heating
- Socket and plug protection scene with latching faults and hysteresis
- Manual sliders, thermal model, charging-speed model
- Error plot, fault log, trip sound and vibration

## Model limits
This is an educational simulation, not a production BMS.
- Scalar EKF with a piecewise-linear OCV curve. No RC (polarization) dynamics, no temperature or aging dependence.
- The thermal and charging-speed models are simplified and tuned for visual clarity, not fitted to a real cell.
- Sensor bias: about 20 mA for a calibrated front end, 100 mA used as an uncalibrated case.

## Run locally
Download `index.html` and open it in any modern browser.

## Next steps
- Fit the OCV curve and R0 from a real dataset
- Add a 1-RC equivalent circuit model
- Compare the EKF with a simple OCV-correction method
- Add SoH or capacity estimation

## Author
Kunal
