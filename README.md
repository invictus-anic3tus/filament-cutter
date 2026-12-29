# 3D Printer Filament Cutter

_Licensed under CC BY-NC-SA 4.0 - Attribution Noncommercial Share Alike_

A reoptimized version of the LH Stinger [filament cutter](https://github.com/lhndo/LH-Stinger/tree/main/User_Mods/Toolhead/Filament%20Cutter%20-%20Orbiter%20-%20Sherpa%20-%20%20%40RPi) for 3D printers with less X axis range required by the cutting mechanism.

Currently only compatible with the Orbiter v2.0/v2.5 and an x-acto no. 11 knife; Sherpa Mini and alternative knife support can be added later if there's interest to do so. (PRs welcome!)

<img width="927" height="637" alt="Cover image" src="https://github.com/user-attachments/assets/e4573750-90c1-490e-b17b-d5ce6a95cbbc" />

## Changes

1. Type 1 lever to increase movement of the cutting blade, decreasing the required movement range
2. Requires a slower cutting speed (roughly half) to increase torque
4. Hinge filament isn't covered by the extruder above it--some other mode of holding the hinge in place must be employed. Recommended is replacing the filament with an M2 button head or socket head screw, fastened to the toolhead below. Or, simply melting the hinge into the body of the cutter using a soldering iron or similar is viable
5. Tolerances made larger for larger nozzle sizes
6. X-acto knife insert edited to better fit knives such as the ones from [this](https://www.aliexpress.us/item/3256808331067380.html) listing.
7. Otherwise, this cutter is a drop-in replacement for the original design

## BoM

Bill of materials same as the original design, as follows:

| Item | Link | Price |
| X-acto No. 11 blade | <https://www.aliexpress.us/item/3256808331067380.html> | $1.81 |
| Rubber band | your favorite rubber band store | ~$1 |
| PTFE Tube 4mm OD 2mm ID | <https://www.aliexpress.us/item/3256806056618135.html> | $2 |
| M2 screw, filament pin or similar | <https://www.aliexpress.us/item/2251832624537980.html> | $2 |

Plus parts for your stopper, i.e. an M3 screw and t-nut.

## Installation

3D print the three pieces in your favorite filament. Except for TPU. And PVA. ABS/ASA is best, or PETG. The main body is printed vertically, on the flat face opposite its opening. It may require brims/mouse ears.

Place the x-acto blade in the arm piece with a recessed spot and test with the other arm piece to make sure it fits. Glue the blade and the two arms together liberally, and clamp shut for a little while to let the glue dry. Thicker glue is preferred, as thin liquids can seep into 3D print imperfections. Now place a bit of PTFE tubing in the central hole, trimming it flush with the sides of the arm. Insert the arm into the main body piece and use a piece of filament, M2 screw, toothpick, hypodermic needle, etc. etc. to hold the PTFE tubing aligned with the small hole near the opening of the main body. You may want to glue this hinge in place too, unless you plan on fastening it otherwise. If unfastened, the filament resisting being cut can easily shove the hinge out of place and/or deform the main body piece.

Install the apparatus between the extruder and the printhead with PTFE along the filament path, and reposition the arm stopper as needed to account for the lessened movement range. Also adjust the filament cutting macro to move the printhead more slowly, as more torque is required per millimeter of motion. Install a rubber band through the arm hole and around the printhead to tension the arm.

As easy as that!

## Contributing

Have an issue? PRs welcome! Can't CAD? Contact me via my profile's contact info and I'll check it out.

<img width="560" height="995" alt="image" src="https://github.com/user-attachments/assets/1a0b4855-dbc7-4255-bcea-cb4f993eb283" />
