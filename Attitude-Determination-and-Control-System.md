# Attitude Determination & Control System 

The Attitude Determination & Control System is used to determine and control the attitude of the satellite via a negative feedback loop.

**Model:** CubeSpace Gen 1 ADCS

## Capabilities

* The ADCS selected is able to complete the 90-degree rotation maneuver required by the CTS-SAT-1 mission, in order to orient the MPI payload's aperature both horizontal and vertical (with respect to the horizon).

## Sun Pointing Faces
| -Z | +Y |
|---|---|
| Sun/Zenith | Opposite Pin Header |

## Fine Zenith/Nadir Cameras

* Camera 1: Zenith-pointing sun-tracking camera
    * Sun shows as a tiny dot
* Camera 2: Nadir-pointing earth-tracking camera
    * Earth shows as massive (most of the frame)
    * Camera can see magnetometer and DCLB boom deployed

## Coarse Sun Sensor Mappings

The Coarse Sun Sensors (CSS) are epoxied onto every face of the satellite, with some faces having two sensors.

| CSS # | CubeSpace ADCS Coordinate | CTS Coordinate | Face Description | CSS Location on Face |
|---|---|---|---|---|
| 1 | +X  | +Z | MPI faceplate | Toward Nadir side
| 2 | +X  | +Z | MPI faceplate | Toward Zenith side
| 3 | -Y | +X | Stack Pin Header face (orbit-anti-normal) | Only one CSS on face |
| 4 | +Y | -X | Opposite to Stack Pin Header face (orbit-normal) | Only one CSS on face |
| 5 | -Z | +Y | Sun/Zenith face | CSS placed closest to Antennas |
| 6 | -X  | -Z | Antenna face | Inner-most CSS, closest to the center of the face |
| 7 | +Z | -Y | Boom/Nadir face | Only one CSS on face |
| 8 | -Z (Unused)  | +Y | Sun/Zenith face | CSS placed farthest away from Antennas - CSS was dead during test and is unused in config |
| 9 | -X | -Z | Antenna face | Outer-most CSS, closest to the edge of the face |
| 10 | Unused | Unused | N/A | N/A |

<details summary="Image of the CSS mappings field notes">
When in doubt, it's tough to beat the immutability of hand-written notes. Image captured 2025-06-21.

<br>

<img width="419" height="672" alt="2025-06-21_ADCS_Sensors" src="https://github.com/user-attachments/assets/7b76b42f-27c6-4242-8caa-d8e8a087217f" />

</details>