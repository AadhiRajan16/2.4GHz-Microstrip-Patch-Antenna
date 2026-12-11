# 2.4 GHz Microstrip Patch Antenna

Electromagnetic design, parametric optimization, and full-wave 3D simulation of a 2.4 GHz inset-fed rectangular microstrip patch antenna in **CST Studio Suite** for 2.4 GHz ISM-band wireless communication applications (Wi-Fi, Bluetooth, and IoT).

## Design Overview
- **Operating Frequency:** 2.4 GHz
- **Substrate Material:** FR-4 Dielectric ($\varepsilon_r = 4.08$)
- **Substrate Dimensions ($W_s \times L_s$):** $80\text{ mm} \times 80\text{ mm}$
- **Substrate Thickness ($h$):** $1.5\text{ mm}$
- **Patch Dimensions ($W \times L$):** $47.0\text{ mm} \times 30.2\text{ mm}$
- **Feed Method:** $50\ \Omega$ Microstrip inset feed
- **Feedline & Inset Dimensions:** Feed width = $2.98\text{ mm}$, Inset depth = $7.16\text{ mm}$, Side gap width = $1.5\text{ mm}$

## Simulation Results
- **Return Loss ($S_{11}$):** $-42.6\text{ dB}$ at resonance ($\approx 2.38\text{ GHz}$), maintaining well below $-10\text{ dB}$ across the $2.4\text{ GHz}$ target frequency
- **Impedance Bandwidth ($-10\text{ dB}$):** $\approx 60\text{ MHz}$ ($2.35\text{ GHz} - 2.41\text{ GHz}$)
- **Directivity & Radiation Pattern:** Peak directivity of **$7.12\text{ dBi}$** with a clean, directional broadside main lobe normal to the patch surface

### Simulation Screenshots
![Antenna Geometry](results/geometry.png)
![Return Loss S11](results/s11.png)
![Radiation Pattern](results/radiation-pattern1.png)
