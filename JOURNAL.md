---
title: "ValleyFlow"
github: "https://github.com/Jaaztillo/valleyflow-hardware"
description: "Open-source, sealed 915 MHz LoRa storm-drain flood sensor network and indoor gateway for the Rio Grande Valley."
created_at: "2026-12-28"
total_time: "7h"
---

# December 28, 2026: Initial Project Setup, Finalized CAD Model, and BOM Update
<!-- fabricate:entry 8374 -->

A lot of ValleyFlow was already built before today: the website, enclosure design, prototyping with loose wires, and the V1 of ValleyFlow was already here, but for V2.1 I came up with new designs around 12/28 but didn't start developing until 12/26, so today I set up the `valleyflow-hardware` repo, finished designing the full waterproof enclosure in Onshape, put the whole assembly together with my KiCad PCB and hardware, and updated the BOM for both the node and the gateway.

## Main Body, O-Ring Seal, and PCB Mount
I designed the enclosure to be 3D printed in ASA since PLA won't hold up with Texas heat and a metal box would block the 915 MHz LoRa signal. On `Enclosure_Body`, I added a top flange with a groove all the way around to fit a 2 mm silicone O-ring cord.

For closing the lid, I put six bridged screw tabs outside the O-ring seal with holes and M3 hex nut pockets on the underside. That way M3 through-bolts clamp straight into metal nuts instead of threading into bare plastic, and none of the lid bolts go into the waterproof cavity.

Inside the box, my KiCad PCB didn't have enough room around the 18650 battery holder for four corner standoffs. Instead, I put two M3 standoffs in the front corners and added a 55 mm wide C-shaped slide-in lip on the battery end to lock that side of the board down flat.

## Lid, Sensor Mount, and Cable Gland
Since I wanted the DFRobot A02YYUW ultrasonic sensor mounted on `Enclosure_Lid`, I extruded two 8 mm x 5 mm blind posts on the outside face so the sensor screws don't go all the way through the 4 mm lid.

At first I didn't want to use a cable gland and just planned on a small hole sealed with silicone, but looking at how the wire has to enter the box, a proper seal makes way more sense, well knowing that it needs to be waterproof. I added a 12.8 mm hole directly below the sensor for an IP68 PG7 cable gland so the cable runs straight down into it with real waterproofing and strain relief.

## Magnet Mounts
After estimating the full built weight of the node at around 285–325 g (~0.7 lbs), I originally thought about just putting one small 2 lb magnet in the center of the bottom. There was a problem though, a single center magnet could let the box twist or peel off from traffic vibration, so I switched to two 22 x 6 mm rubber-coated M4 pot magnets which had 4.41 lbs of pull force each, and spaced them near the ends on external bottom tabs.

## Full Assembly, Fixes in Section View, and Exports
I exported `NodePCB_V2.1.step` from KiCad and imported it into Onshape, pulled in the M3/M4 screws and hex nuts from Standard Content, and modeled the magnets, sensor, and PG7 gland (including its 19 mm inside locknut) to check real fitment.

Slicing the assembly in Section View did make me catch a few issues that I would've missed before printing though:
- The PG7 gland's 19 mm inside locknut was sitting right up against the inner wall with no room to actually spin it onto the threads, so I shifted the gland hole closer to the sensor.
- My magnet holes were originally tucked too far under the box floor, which put the M4 nuts inside the cavity, and one magnet mate had a gap on the stud. I fixed that so the magnets sit flush and the M4 nuts stay completely outside the cavity.
- Checked clearance above the PCB to make sure the 18650 battery holder and the stacked XIAO + LoRa boards clear the lid and PG7 locknut.

Once everything lined up cleanly, I exported `Enclosure_Body.stl`, `Enclosure_Lid.stl`, and `Node_Assembly.step` and pushed them to `node/cad/`.

![Enclosure_2](https://fabricate.hackclub-assets.com/9c1bd0816e12ce9d4aa8aa154450c23771da5b2ebcb6063b7af0608e9a2ee55b/image-png/06a8b0b8-c0a2-4cff-8ca8-9267c350a536.png)
![Enclosure_1](https://fabricate.hackclub-assets.com/2b9accb70706da909fba1b0bdf38991fb4e1c47d3a404f58bf3b3d83029173ad/image-png/c9e49868-4a50-4451-aec9-6b856918a3d9.png)
![Enclosure_0](https://fabricate.hackclub-assets.com/f82ed039e2285389cb63980a7e2899486dd538ae727a735843a20cb58d024425/image-png/93051eb4-2c1b-4910-a1c2-8b45dca23d74.png)

## Updated BOM
I also updated the BOM to include all the new mechanical parts (ASA filament, PG7 gland, 2 mm silicone O-ring cord, two 22 mm pot magnets, and stainless M3/M4 hardware), which adds about $11.13 per node:
- **Manhole Node:** ~$47.73 in raw parts (~$66–$70 delivered, still under my $75 target).
- **Indoor Gateway:** ~$9.40 in raw parts (~$16 delivered) since it's just the XIAO ESP32-C3 + Wio-SX1262 plugged into a standard USB-C charger.

## In Addition to all this I want to also show my new schematic and PCB from KiCad even though I had worked on it the day before but it would be best to show here also.

![](https://fabricate.hackclub-assets.com/f3170b690643af42da2c4cbf5ce6bfb177e3dafef9702aa405e02b54e6f0ee5a/image-png/PCB_0.png)
![](https://fabricate.hackclub-assets.com/499b0222468d71d5a682492849c4b1436eabb1dd91eacbffdf15dadf13592099/image-png/Schematic_0.png)

## What's Next
Now that the CAD, PCB exports, and BOM are lined up, I still need to continue with out-reach, and order the pilot parts, so that I can finally and hopefully move into bench and drain testing.

**Total time spent: 7h**

# December 29, 2026: Updated Website and Sent Emails

## Updated Website With Live Storm Radar
I updated the website to contain a live storm radar + storm legend on the map via NEXRAD and auto-refreshing overlays for residents to see.

There was a problem that I ran into though, where Next.js 16 threw a prerender error due to Date.now() running on initial load for the radar refresh timer, but no problem because I fixed it by moving it into a useEffect.

<img width="1920" height="1080" alt="Website_Radar" src="https://github.com/user-attachments/assets/5bfe5aa1-6b55-4ea5-aae7-58b0612a1ac6" />

## Sent Emails For Approval
I also sent an email to the public works team of my city, to ask for permission to actually use drains in my neighborhood to deploy my first 2 nodes and gateway once finished.

<img width="1920" height="1080" alt="Approval_Email" src="https://github.com/user-attachments/assets/0e236aae-69ee-4fd7-b63b-6fc9b92d8092" />

**Total time spent: 2h**
