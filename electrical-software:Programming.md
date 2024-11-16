====== Programming ======
This page is primarily for Software's usage. It's to help new members know what training they need to do to be able to meaningfully contribute, along with a list of purposefully-programming (not member-training pieces to prove their readiness) code. Most of this information is covered on the [[https://github.com/CalgaryToSpace/CTS-SAT-1-OBC-Firmware|CTS-SAT-1 Firmware GitHub repository]].

===== What Newbies Need To Train =====
This is a list of the training that new software members should complete before being freely allowed to program things for the subteam. See also the Contributing section for code best practices. 
  - [[https://github.com/CalgaryToSpace/CTS-SAT-1-OBC-Firmware/blob/main/docs/00_Getting_Started.md|Getting Started]]
  - [[https://github.com/CalgaryToSpace/CTS-SAT-1-OBC-Firmware/blob/main/docs/Emulating_Subsystems.md|Emulating Subsystems]]
  - [[https://github.com/CalgaryToSpace/CTS-SAT-1-OBC-Firmware/blob/main/cts1_ground_support/README.md|Ground Support firmware overview]]

===== What's Been Done =====
The Software team uses GitHub [[https://github.com/CalgaryToSpace/CTS-SAT-1-OBC-Firmware/issues|Issues]] and [[https://github.com/CalgaryToSpace/CTS-SAT-1-OBC-Firmware/pulls|Pull Requests]] to keep track of tasks and completion, as well as the contributors thereto. Each major subsystem of the satellite requires its own code, including but not limited to: 
  - EPS (in progress, Parker L)
  - GPS (not yet started)
  - Antenna (in progress, Kale F)
  - ADCS (in progress, Nadeem M)
  - MPI (in progress, Dr. Burchill)
  - LittleFS (in progress, Saksham P)
  - FreeRTOS (in progress, Chris K)
  - Flash Memory (TBD)
  - Camera (not yet started)

Additional important components of the software which are contained in all programs include:
  - Telecommands (to communicate with the satellite)
  - Unit Tests (to ensure the code is valid)

===== Contributing =====
This is a document that outlines the coding practices expected when contributing changes to the firmware:
  - [[https://github.com/CalgaryToSpace/CTS-SAT-1-OBC-Firmware/blob/main/docs/C_General_Guidelines.md|C General Guidelines]]
  - [[https://github.com/CalgaryToSpace/CTS-SAT-1-OBC-Firmware/blob/main/docs/C_Namespaces.md|C Namespaces]]
  - [[https://github.com/CalgaryToSpace/CTS-SAT-1-OBC-Firmware/blob/main/docs/C_Unit_Tests.md|C Unit Tests]]
  - [[https://github.com/CalgaryToSpace/CTS-SAT-1-OBC-Firmware/blob/main/docs/Telecommand_Spec.md|Telecommand Specification]]