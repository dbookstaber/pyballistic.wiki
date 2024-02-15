# Atmospheric calculations
From the [U.S. Standard Atmosphere, 1976](https://www.ngdc.noaa.gov/stp/space-weather/online-publications/miscellaneous/us-standard-atmosphere-1976/us-standard-atmosphere_st76-1562_noaa.pdf) model, from sea level to 11km altitude:

* H = altitude
* $g_0 = 9.80665 \text{ m/s²}$  (Gravitational constant at sea level)
* $T_0 = 288.15 \text{ K}$  (Standard temperature at sea level)
* $M_0 = 28.9644 \text{ kg/kmol}$  (Mass of dry air)
* $L_m = -6.5 \text{ K/km}$  (Temperature Lapse Rate)
* $R^* = 8.31432 \times 10^{-3} \text{ N·m/(kmol·K)}$  (Gas constant)

Standard temperature at altitude $T_m(H) = T_0 + L_m \cdot H$

Standard pressure at altitude $P(H) = P_b \left( 1+ \frac{H \cdot L_m}{T_m} \right)^{\frac{-g_0 \cdot M_0}{R^* \cdot L_m}} $