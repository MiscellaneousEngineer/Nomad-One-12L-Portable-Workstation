# Desktop-Laptop


My custom portable case for desktop components - I've been working on this for about a year (i've built 3 versions, designed 5) and here's my final version! Designed to be buildable by anyone with a 3d printer and some filament, and it also features an optional sheetmetal case to give it a finished look - one warning though, it's watercooled.
If you want a powerful portable desktop computer, here's the platform for it!

I decided to do this as I needed a powerful, modular but portable computer, so a normal computer or laptop just wasn't going to cut it. (neccesity drives innovation right?

I went through several versions which can be found in the version logs, and am currently developing version 4.

The current version features:
  - Mini - ITX motherboard footprint
  - Footprints for two 500W DC-ATX converters
  - Framework for a screen
  - Space for a keyboard (Fits a Keychron K1 perfectly)
  - One footprint for a 2.5" SSD
  - Space for a 320*30mm radiator
  - A watercooling "starter pack" for your PC



My aim for this project is to make an open source foundation for anyone wanting to make their own briefcase computer - basically a SFF case on steroids.
The case is designed to be 3D printable and provides the base cooling system - Radiator, reservoir, pump, fans. The case also provides a footprint for a Mini ITX board and a GPU slot that can fit pretty large cards (this does need some editing in your preffered CAD software to fit your card). It also provides footprints for two 500W HiFi DC-ATX converters from HDPLEX. The rest of the plastic case is built around these core features to provide support. A sheetmetal case can be made (included in CAD file) that the plastic case slides into, giving it a more finished look as well as superior strength. The plastic case also provides hinges to mount the lid and screen as well as the power buttons.

The power supplies can be swapped out if you don't need to run it off of DC power (the HDPLEX GaN 500W psus should work). You can also run it on just one DC-ATX psu if your components fall within the power budget.
Equally, the screen can also be swapped out for whatever you want, once again all you need to do is edit the frame to fit your screen (and make sure it's not large).

The case has been designed as 3 main "modules" for ease of assembly and maintenance + decent printability. It uses heat set inserts where needed (quite a lot really) and has been designed with screew acessibility in mind.
There is space here and there for extra things if you want, such as in the front module, with some editing you can likely integrate a USB hub - I'll likely do that to have an SD slot, if so it'll be included in the files.

If you feel brave enough to build it, download the cad files (edit as needed) and 3d print all of the subframes, some will need gluing - check the CAD files, and well then assemble using CAD files. The limited wiring you have to do is included in a schematic (you'll need to adapt your keyboard to plug into the motherboard USB header pins if you don't want to run the cable to the outside.
You will need to design your own I/O shields for your GPU and motherboard, just make sure they slot in right.

All parts needed to make the case are in the BOM.

TL,DR :
Custom suitcase style case for desktop computers.

A new case with DFM in mind is in production, aiming to adress the issues in this prototype.

CAD renders of Version 6 (Current)

<img width="2561" height="1227" alt="V3_Assembly_2026-Mar-30_06-45-58PM-000_CustomizedView14684075807" src="https://github.com/user-attachments/assets/2865ef70-c703-4ec2-b79c-ce5612db9288" />
<img width="2561" height="1227" alt="V3_Assembly_2026-Mar-30_06-46-54PM-000_CustomizedView742209334" src="https://github.com/user-attachments/assets/669993c3-ddb8-4020-bee6-29b96db65856" />
<img width="2561" height="974" alt="V3_Assembly_2026-Mar-30_06-50-27PM-000_CustomizedView1013052822" src="https://github.com/user-attachments/assets/41c03369-8e18-47a1-94ed-6b8bb56a79be" />
<img width="2561" height="1227" alt="V3_Assembly_2026-Mar-30_06-53-11PM-000_CustomizedView72778554890" src="https://github.com/user-attachments/assets/e4970bbe-178f-4993-a95e-7f7013c282a9" />
<img width="2561" height="1227" alt="V3_Assembly_2026-Mar-30_06-54-54PM-000_CustomizedView23386270201" src="https://github.com/user-attachments/assets/65a7eead-e916-455f-8c4a-f8a15edf20ae" />
<img width="2561" height="974" alt="V3_Assembly_2026-Mar-30_07-00-09PM-000_CustomizedView16263397585" src="https://github.com/user-attachments/assets/0cd613a7-883c-4756-a872-bd33a1ad04e5" />
<img width="2561" height="974" alt="V3_Assembly_2026-Mar-30_07-00-53PM-000_CustomizedView16126623403" src="https://github.com/user-attachments/assets/9483f182-1a88-4c95-84ca-ec7a3b8e0f68" />









Licence footnote generated using AI, proof read by me with the official licence as reference.
## License

This project is licensed under the Creative Commons 
Attribution-NonCommercial-ShareAlike 4.0 International License (CC BY-NC-SA 4.0).

You are free to:
- Share — copy and redistribute the material
- Adapt — remix, transform, and build upon the material

Under the following terms:
- Attribution — You must give appropriate credit.
- NonCommercial — You may not use the material for commercial purposes.
- ShareAlike — Derivatives must be licensed under the same terms.

Full license text: https://creativecommons.org/licenses/by-nc-sa/4.0/

### Required Attribution

If you use or adapt this project, you must:

- Credit: [Your Name]
- Link to this repository
- Indicate if changes were made
- State that it is licensed under CC BY-NC-SA 4.0
