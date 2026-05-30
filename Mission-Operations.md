CTS-SAT-1 mission operations are carried out by members of the CalgaryToSpace team, as well as Dr. Burchill's research group.

Mission operations encompass the planning and execution of telecommand scheduling, operating the satellite during overpasses, system commissioning (especially of the ADCS), and decisions related to scientific data collection.

## Major Milestones

Timestamps of milestones are in local time in Calgary (`America/Edmonton` timezone), which alternates between UTC-6 and UTC-7. Timestamps are generally +/- 15 minutes.

* **2026-05-03 01:00 -6:00** - FrontierSat launched on the CAS500-2 SpaceX Falcon 9 mission.
* **2026-05-03 02:17:19 -6:00** - FrontierSat was deployed and powered on.
    * Timestamp derived based on EPS uptime from first received beacon packet via SatNOGS.
* **2026-05-03 03:44:11 -6:00** - First beacon observed via the SatNOGS network. FrontierSat confirmed operational on-orbit.
* **2026-05-10 11:59 -6:00** - First successful telecommand uplinks.
* **2026-05-10 12:32 -6:00** - More successful telecommand uplinks. Successfully set the message in the beacon packets to "Happy Mother's Day from CTS FrontierSat". Successfully synced the satellite's time via radio telecommand.
* **2026-05-11 12:13 -6:00** - Used a telecommand to reboot the EPS in attempt to fix the battery/solar panel reporting glitch.
* **2026-05-22 11:52 -6:00** - Enabled ADCS power for the first time, and stored angular rates to a file.
* **2026-05-24 06:37:45 -0:00** - First telecommand response downlink received via SatNOGS.
* **2026-05-26 12:11 -6:00** - Installed the [T/R Switch PCB, Rev 1](https://github.com/CalgaryToSpace/CTS-Ground-Station-UHF-Antenna-Switch) in the control room and successfully uplinked command(s) through it.
* **2026-05-28 22:40:57 -0:00** - Beginning of intentionally downlinking tons of command responses (>100) to validate the capabilities of the SatNOGS network. Downlinked many copies of EPS data, root filesystem listing, ADC battery voltage read, and ADCS identification.
