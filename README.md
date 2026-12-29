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
- `node/pcb/` — KiCad V2.1 schematic, PCB layout, libraries, and Gerber/drill exports
- `node/cad/` — Onshape waterproof ASA enclosure & magnetic mount files
- `node/firmware/` — XIAO ESP32-C3 + Wio-SX1262 + A02YYUW C++ deep-sleep firmware
- `gateway/firmware/` — Home Wi-Fi LoRa receiver & telemetry forwarder
