# ValleyFlow Hardware (`valleyflow-hardware`)

ValleyFlow is an open-source flood sensor network I'm building to prove that my community isn't limited by our resources or education. Each battery-powered storm-drain node uses a custom PCB, an ultrasonic sensor, and 915 MHz LoRa inside a sealed 3D-printed enclosure with magnets and rubber so it can connect to manholes and last through the Texas heat and heavy rain. The nodes send live street-level water data to an indoor gateway, which updates a live flood map for the Rio Grande Valley (RGV). I'm keeping the PCB, CAD enclosure, website, and firmware for the drain monitor and gateway all open source to help protect local streets and inspire the next generation in my community.

- **Live Map & Website:** https://valleyflow-rgv.vercel.app
- **Website Repo:** https://github.com/Jaaztillo/valleyflow-website
- **GoFundMe Campaign:** https://gofund.me/5453b62e2

## Hardware Stack (V2.1)
- **MCU & Radio:** Seeed Studio XIAO ESP32-C3 + Wio-SX1262 (915 MHz LoRa)
- **Sensor:** DFRobot A02YYUW IP67 ultrasonic sensor (power-gated via AO3401A P-MOSFET + 100 kΩ pull-up)
- **Power:** 3.7V 18650 Li-ion battery in an MPD `BK-18650-PC2` holder
- **PCB:** Custom 2-layer KiCad board (`81.5 × 49.0 mm`)
- **Enclosure:** Custom Onshape 3D-printed ASA waterproof magnetic housing

## Repository Layout
- `node/pcb/` — KiCad V2.1 schematic, PCB layout, libraries, Gerber/drill exports, and PCB .STEP file
- `node/cad/` — Onshape waterproof ASA enclosure & magnetic mount files (.STL, .STEP)
- `node/firmware/` — XIAO ESP32-C3 + Wio-SX1262 + A02YYUW C++ deep-sleep firmware
- `gateway/firmware/` — Home Wi-Fi LoRa receiver & telemetry forwarder

# Images

## CAD
<img width="1869" height="920" alt="Enclosure_0" src="https://github.com/user-attachments/assets/9de2865e-85fa-4c76-991e-5cc551c62014" />
<img width="1871" height="920" alt="Enclosure_1" src="https://github.com/user-attachments/assets/1f32ccd0-ac91-424e-aea6-b686dfcfb1f4" />
<img width="1869" height="917" alt="Enclosure_2" src="https://github.com/user-attachments/assets/df5a46c6-fbd5-4759-b1f8-529e03d474cf" />

## ELECTRONICS
<img width="1920" height="1034" alt="Schematic_0" src="https://github.com/user-attachments/assets/ec4ee0d5-8ce5-4eed-a56d-b867af615aa2" />
<img width="1920" height="1032" alt="PCB_0" src="https://github.com/user-attachments/assets/3a733b05-8ea3-48cb-b40d-f43325936175" />

## WEBSITE
<img width="1920" height="1080" alt="Website_0" src="https://github.com/user-attachments/assets/a7ce9663-4584-4d43-9c61-320d0e4e899b" />
