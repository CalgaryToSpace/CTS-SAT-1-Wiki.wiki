# Programming
This page is primarily for Software's usage. It's to help new members know what training they need to do to be able to meaningfully contribute, along with a list of purposefully-programming (not member-training pieces to prove their readiness) code. Most of this information is covered on the [[CTS-SAT-1 Firmware GitHub repository|https://github.com/CalgaryToSpace/CTS-SAT-1-OBC-Firmware]].

## What Newbies Need To Train
This is a list of the training that new software members should complete before being freely allowed to program things for the subteam. See also the Contributing section for code best practices. 
  - [[Getting Started|https://github.com/CalgaryToSpace/CTS-SAT-1-OBC-Firmware/blob/main/docs/00_Getting_Started.md]]
  - [[Emulating Subsystems|https://github.com/CalgaryToSpace/CTS-SAT-1-OBC-Firmware/blob/main/docs/Emulating_Subsystems.md]]
  - [[Ground Support firmware overview|https://github.com/CalgaryToSpace/CTS-SAT-1-OBC-Firmware/blob/main/cts1_ground_support/README.md]]

## What's Been Done
The Software team uses GitHub [[Issues|https://github.com/CalgaryToSpace/CTS-SAT-1-OBC-Firmware/issues]] and [[Pull Requests|https://github.com/CalgaryToSpace/CTS-SAT-1-OBC-Firmware/pulls]] to keep track of tasks and completion, as well as the contributors thereto. Each major subsystem of the satellite requires its own code, including but not limited to: 
  - EPS: Parker L ([@DeflateAwning](https://github.com/DeflateAwning))
  - GPS: TBA
  - Antenna: Kale F ([@KaleF07](https://github.com/KaleF07))
  - ADCS: Nadeem M ([@DeemDeem52](https://github.com/DeemDeem52))
  - MPI: Dr. Burchill ([@JohnathanBurchill](https://github.com/JohnathanBurchill))
  - LittleFS: Saksham P ([@Saksham-P](https://github.com/Saksham-P))
  - FreeRTOS: Chris K ([@christopherkinyua](https://github.com/christopherkinyua))
  - Flash Memory: Marko V ([@Makiv1](https://github.com/Makiv1))
  - Camera: TBA

Additional important components of the software which are contained in all programs include:
  - Telecommands (to communicate with the satellite)
  - Unit Tests (to ensure the code is valid)

## Contributing
This is a document that outlines the coding practices expected when contributing changes to the firmware:
  - [[C General Guidelines|https://github.com/CalgaryToSpace/CTS-SAT-1-OBC-Firmware/blob/main/docs/C_General_Guidelines.md]]
  - [[C Namespaces|https://github.com/CalgaryToSpace/CTS-SAT-1-OBC-Firmware/blob/main/docs/C_Namespaces.md]]
  - [[C Unit Tests|https://github.com/CalgaryToSpace/CTS-SAT-1-OBC-Firmware/blob/main/docs/C_Unit_Tests.md]]
  - [[Telecommand Specification|https://github.com/CalgaryToSpace/CTS-SAT-1-OBC-Firmware/blob/main/docs/Telecommand_Spec.md]]