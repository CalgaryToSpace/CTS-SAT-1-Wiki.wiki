# Onboard Computer (OBC)


The Onboard Computer (OBC) is a custom PCB, design in-house by CalgaryToSpace members.

The following are the GitHub Repos for the OBC:
  * https://github.com/CalgaryToSpace/CTS-SAT-1-OBC-PCB
  * https://github.com/CalgaryToSpace/CTS-SAT-1-OBC-Firmware

The OBC is centered about an STM32L4R5 microcontroller running custom firmware, written in C.

The OBC launched on FrontierSat is OBC Rev 1.4.

## Features

* 4x MT29F1G01ABAFDSF 1Gib (128MiB) flash memory chips
* Picoblade connectors to most other subsystems
* Temperature sensor
* RF switch, controlled by firmware, to select between Dipole Antenna A and Dipole Antenna B
* RS-422 transceiver for interfacing with the MPI payload

## Errata

The following defect(s) were noted after-the-fact on the Rev 1.4 OBC flown on FrontierSat.

### HSE Clock Output Capacitor

The only known defect on OBC Rev 1.4 on FrontierSat is that the High-Speed External Clock (HSE) has a 15 pF capacitor placed on the net from the TXCO's output to the STM32's clock input. The TXCO (Temperature-Compensated Crystal Oscillator) has a rated max output load of 15 pF; thus, a 15 pF capacitor plus the STM32's capacitance exceeds the max rating. An ideal fix would be to remove the capacitor, or replace it with an appropriate capacitor (e.g., 1 pF <= C <= 5 pF). The design error was only noticed after AI&T and vibration testing, and thus required a software remediation.

As a remediation, the STM32 boots up using its High-Speed Internal (HSI) clock, then switches to HSE upon issuing a telecommand. The HSE clock appears to work fine, but there was a fear that it would fail partway through the mission due to overloading. If the HSE fails, then the STM32's independent watchdog will cause a reboot, which resets the system clock source to the HSI oscillator.

## Manufacturing

### PCB Order

The OBC flown on FrontierSat (Rev. 1.4) was manufactured and factory-assembled by 7PCB. It has 6 layers. It was assembled with lead-free solder.

The board has impedance control for 50 ohm RF traces (single-ended) and 100 ohm differential RS-422 traces. All passives are rated to the AEC-Q200 standard.

Previous revisions of the PCB were ordered from JLCPCB using their JLC04161H-2116A stackup configuration. Rev 1.4, ordered from 7PCB, used a stackup based on that JLCPCB configuration.

### Post-Order Addition (Conformal Coating)

After receiving the PCBA (assembled PCB) from 7PCB, the PCB was coated in a conformal coating of sorts to prevent "tin whiskers", a risk of prolonged exposure to the vacuum of space. The PCB was at risk of tin whiskers because it was assembeld using lead-free tin solder at 7PCB, due to cost and timeline constraints. While there are likely more official conformal coatings, we used the available 3M 2216 Gray epoxy used everywhere else on the satellite, and coated all exposed leads and solder points on the OBC.

### Post-Order Testing

Below is a non-exhaustive list of some of the electrical tests done on the PCB. Note that far more exhaustive integration-style testing was done which relied heavily on the firmware and interfacing with the actual subsystems. A full test plan (far more detailed than the description here) was created and executed in the testing of the OBC. 

1. Impedance check on the RF traces through the RF switch.
2. RF isolate checks on the RF switch.
3. Flashed minimal "blinky" and "hello world" programs with internal HSI clock.
4. Flashed minimal "blinky" and "hello world" programs with the external HSE clock. The HSE clock was probed with an oscilloscope to validate its waveform.
5. UART communication into a USB-to-UART converter, sending a "hello world"-type message, for each UART port.
6. Probed the LSE (Low-Speed External) oscillator
7. By the point we completed board bring-up testing on OBC Rev 1.4, the bulk of the firmware was complete. Most telecommands involving communication to other subsystems were executed and validated (e.g., fetching the flash module version ID, fetching the GNSS version ID, etc.). Communication lines were probed with a scope to confirm waveform shape.

## Feature: RF Switch

The RF switch is designed to pick the "best" of the two orthoganal dipole antennas on the satellite. By default, the firmware controls it to toggle between each antenna every 20 seconds.

[SatNOGS Observation 15011710](https://network.satnogs.org/observations/15011710/) shows nominal operation of the switch in its default control state (toggle every 20 seconds). During that observation, the satellite executes a continuous data downlink, while in such an attitude that one antenna communicates strongly/clearly with that ground station, whereas the other antenna is notably weaker. As a result, clear bands form in the waterfall, alternating every 20 seconds. 

## Mission Requirements/Constraints

| **ID** | **Requirement Description**                                                                                                                   | **Rationale**                                                                                                                                               | **Verification Methods** | **Verification Description**                                                                        | **Supported Requirements**           |
|--------|-----------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------|-----------------------------------------------------------------------------------------------------|--------------------------------------|
| OBC-1  | The OBC shall interface with the MPI.                                                                                                         | Payload operated through ground commands relayed by OBC.                                                                                                    | Testing                  | Try all commands, echo from MPI to confirm                                                          | MOP-1, MOP-2, MOP-4                  |
| OBC-2  | The OBC shall program the MPI with updated flight software.                                                                                   | This is necessary to allow any firmware updates to the MPI.                                                                                                 | Demonstration            |                                                                                                     |                                      |
| OBC-3  | The OBC shall verify that flight software uploaded from the ground is not corrupted.                                                          | This will ensure that the correct code is uploaded and that it has not been corrupted.                                                                      |                          |                                                                                                     | MOP-1 through MOP-8                  |
| OBC-4  | The OBC shall have sufficient storage for software, redundant software and data.                                                              | Required to operate payloads and collect science data.                                                                                                      |                          |                                                                                                     | MOP-1 to MOP-8, MOP-10               |
| OBC-5  | The OBC shall interface with the ADCS                                                                                                         | The mission requires control of the satellite's altitude from the ground. Manual adjustments will be made via commands to be received & relayed by the OBC. | Testing                  | Try all needed commands to see if they are successfully received.                                   | MOP-1 to MOP-3, MOP-6 to MOP-8       |
| OBC-6  | The OBC shall interface with the GPS                                                                                                          | MPI data stored on the OBC needs to be stamped with time and position data acquired by the GPS                                                              |                          |                                                                                                     | MOP-3                                |
| OBC-7  | The OBC shall interface with the Communication subsystem.                                                                                     | The OBC will transmit stored data and relay telecommands from the groundstation to complete operations.                                                     | Testing                  | Try all needed commands to see if they are successfully received by communications microcontroller. | MOP-1, MOP-2, MOP-4 to MOP-7, MOP-10 |
| OBC-8  | The OBC shall interface with the deployment mechanism for the DCLB.                                                                           | Observing properties of the boom is a primary purpose of the mission. A method for manual control is needed.                                                | Testing                  |                                                                                                     | MOP-5, MOP-6, MOP-10                 |
| OBC-9  | The OBC shall interface with the camera.                                                                                                      | The camera is the means by which the boom will be observed. A method of manual control is needed.                                                           |                          |                                                                                                     | MOP-6                                |
| OBC-10 | The OBC shall interface with the EPS.                                                                                                         | The OBC will toggle power to the distribution system so all other modules can be operated.                                                                  | Testing                  | Try commands to see if power to subsystems is toggled successfully.                                 | MOP-1 to MOP-8, MOP-10               |
| OBC-11 | The OBC shall decrypt signals received through the antenna                                                                                    | This is necessary to receive telecommands and transmit data                                                                                                 | Testing                  | Show that signals can be successfully sent and received.                                            | MOP-8                                |
| OBC-12 | The OBC shall encrypt signals transmitted through the antennae                                                                                |                                                                                                                                                             |                          |                                                                                                     | MOP-4, MOP-6, MOP-7                  |
| OBC-13 | The OBC shall isolate and correct errors caused by radiation events                                                                           | The CubeSat will be continually exposed to radiation, which can cause data corruption or crashing of the computer                                           | Testing                  | Simulate state of corrupted data and show that OBC successfully reboots.                            | MOP-1 through MOP-8                  |
| OBC-14 | The OBC shall receive telecommands from the ground.                                                                                           | The state and operation of each subsystem is determined by the software mode                                                                                |                          |                                                                                                     | MOP-1 to MOP-8, MOP-10               |
| OBC-15 | The OBC shall stamp MPI data with location and time data from the GPS                                                                         |                                                                                                                                                             |                          |                                                                                                     | MOP-3                                |
| OBC-16 | The OBC shall have at least three independent RF inhibits to prohibit inadvertent RF transmission                                             |                                                                                                                                                             |                          |                                                                                                     |                                      |
| OBC-17 | The OBC shall have at least three independent inhibits to prohibit the inadvertent release of any deployable structures.                      |                                                                                                                                                             |                          |                                                                                                     |                                      |
| OBC-18 | The OBC shall include an RBF pin, which cuts all power to the satellite once it is inserted into the satellite.                               |                                                                                                                                                             |                          |                                                                                                     |                                      |
| OBC-19 | The RBF pin and all CubeSat umbilical connectors shall be within the designated access port locations if available on the CubeSat's dispenser |                                                                                                                                                             |                          |                                                                                                     |                                      |
| OBC-20 | RTC frequencies shall be less than 320 kHz.                                                                                                   |                                                                                                                                                             |                          |                                                                                                     |                                      |
