CTS-SAT-1 mission operations are carried out by members of the CalgaryToSpace team, as well as Dr. Burchill's research group.

Mission operations encompass the planning and execution of telecommand scheduling, operating the satellite during overpasses, system commissioning (especially of the ADCS), and decisions related to scientific data collection.

## Satellite Identity

* NORAD ID: 69015
* International Designator (COSPAR ID): 26100AM or 2026-100AM
* Registered Satellite Name: FRONTIERSAT
* SatNOGS Satellite ID: [GGCH-4346-1583-9419-5634](https://db.satnogs.org/satellite/GGCH-4346-1583-9419-5634/)

## Milestones/Events

Timestamps are generally +/- 15 minutes, especially for actions completed during overpasses. Most UTC timestamps are derived precisely from SatNOGS data. This list includes events that range from fun (see: first emoji downlinked) to exciting (see: first image captured) to brutally honest (see: first filesystem anomaly).

Above all, this list aims to capture general power and orbit-affecting events explicitly, in an aim to assist LEO deorbit model development research. We aim to accurately capture every ADCS actuator operation performed (i.e., operations which affect the satellite's drag properties).

* **2026-05-03 01:00 -06:00** - The [SpaceX Falcon 9 (Block 5)](https://en.wikipedia.org/wiki/List_of_Falcon_9_and_Falcon_Heavy_launches) rocket carrying FrontierSat launched. The [CAS500-2 mission](https://www.spacex.com/launches/cas500-2), a rideshare with 45 satellites total, was SpaceX flight #635.
    * FrontierSat was manifested by ExoLaunch, our wonderful launch provider. ExoLaunch manifested 24 out of 45 payloads/satellites on this Falcon 9 mission.
* **2026-05-03 02:17:19 -06:00** - FrontierSat was deployed and powered on.
    * Timestamp derived based on EPS uptime from first received beacon packet via SatNOGS.
* **2026-05-03 03:44:11 -06:00** - First beacon observed via the SatNOGS network. FrontierSat confirmed operational on-orbit.
* **2026-05-10 11:59 -06:00** - First successful telecommand uplinks.
* **2026-05-10 12:32 -06:00** - More successful telecommand uplinks. Successfully set the message in the beacon packets to "Happy Mother's Day from CTS FrontierSat". Successfully synced the satellite's time via radio telecommand.
* **2026-05-11 12:13 -06:00** - Used a telecommand to reboot the EPS in attempt to fix the battery/solar panel reporting glitch/anomaly, where the EPS reports 0 battery voltage and 0 solar panel voltage/current until rebooted. Issue onset is after 8-48 hours of EPS uptime.
* **2026-05-12 18:00:03 -00:00:** First self-check on record in orbit (no failures).
* **2026-05-22 11:52 -06:00** - Enabled ADCS power for the first time, and stored angular rates to a file.
* **2026-05-24 06:37:45 -00:00** - First telecommand response downlink received via SatNOGS.
* **2026-05-26 12:11 -06:00** - Installed the [T/R Switch PCB, Rev 1](https://github.com/CalgaryToSpace/CTS-Ground-Station-UHF-Antenna-Switch) in the control room and successfully uplinked command(s) through it.
* **2026-05-28 22:40:57 -00:00** - Beginning of intentionally downlinking tons of command responses (>100) to validate the capabilities of the SatNOGS network. Downlinked many copies of EPS data, root filesystem listing, ADC battery voltage read, and ADCS identification.
* **2026-05-30 20:24:36 -00:00** - First `BULK_FILE_DOWNLINK`-type packet downlink (and received by SatNOGS). Packet contained initial ADCS commissioning data from 2026-05-22.
* **2026-05-30 15:28 -06:00** - ADCS file decoded. Initial angular rates, as of 2026-05-22, were approximately 1 degree/second, as measured by the rate sensors, or 0.1 degree/second measured in the "approximate" telemetry request. The rate sensors are presumably more accurate.
* **2026-05-30 23:53 -06:00** - Requested ADCS coarse sun sensor values for the first time, alongside EPS solar panel power data. Received data wasn't too useful yet, but 
* **2026-05-31 07:09:10 -00:00** - First `LOG_MESSAGE`-type packet downlinked (and received by SatNOGS) after enabling the radio log sink.
* **2026-05-31 08:42:21 -00:00** - First `LOG_MESSAGE` packet containing an emoji downlinked.
* **2026-05-31 12:09 -06:00** - Uplinked telecommand to switch to the HSE (High-Speed External) clock on the OBC, which enables more accurate timekeeping. Subsequent logs and telecommand responses indicate the switch was successful, and that time syncs with the EPS are occuring less frequently than before (i.e., OBC timekeeping is more accurate).
* **2026-06-01 05:38:53 -00:00** - Confirmed the firmware's [SHA256 hash is correct (matches the `sat-1-rc3` tag's comments)](https://github.com/CalgaryToSpace/CTS-SAT-1-OBC-Firmware/releases/tag/sat-1-rc3) in orbit for the first time. We can now be confident that any potential bitflips in the firmware occurred _after_ this point in time.
* **2026-06-01 06:27:40.546 -00:00** - First camera image captured into `camera/2026-06-01_capture.img` (with associated execution record `camera/2026-06-01_capture.run`). Not downlinked until later, but captured. Unknown satellite pointing. Captured using `d` (daylight) lighting mode. Intention: Confirm the Deployable Composite Lattice Boom (DCLB) survived the launch undeployed.
* **2026-06-01 08:24:50 -00:00** - First filesystem anomaly. A summary of the anomaly is in [CTS-SAT-1 Firmware Issue #653](https://github.com/CalgaryToSpace/CTS-SAT-1-OBC-Firmware/issues/653). Bulk file downlink commands started failing with LFS Error Code `-12` (`NOMEM`) due to FreeRTOS malloc failures, due to the bulk downlink feature lacking `lfs_file_close()` calls on completion. There were no further symptoms, and a system reboot resolves all issues. The issue occurs only after >38 bulk file downlinks.
* **2026-06-02 07:05:16 -00:00** - First GNSS timestamp collected to a file (GPS time `2421,198334.004`, collected into `gnss_data/20260602.gnss`). The rest of the GNSS file contains `RXSTATUSEVENTA` logs from the GNSS with error message `"<15% available SVs tracked well"`.
* **2026-06-05 21:38:19 -00:00** - First GNSS `BESTXYZA` packet received via SatNOGS! With the satellite still tumbling, reliable GNSS fixes are sporadic. This datum indicates the satellite's speed is 7686.501 m/s.
* **2026-06-07 00:46 -06:00** - Uplinked commands for the first ADCS detumbling actions.
* **2026-06-07 09:33:10 -00:00** - ADCS entered the "detumbling" control mode (with a 10 minute timeout). With roll rates already at \<1 degree/s, it is likely that this had no functional effect on the satellite, but was an important step in the ADCS commissioning progression. However, as detumbling mode attempts to put the satellite into a Y-Thomson spin, it is probable that the spacecraft remained in a Y-Thomson spin thereafter.
    * `adcs_attitude_control_mode(1,600)`
* **2026-06-11 01:01:00 -06:00** - Activated ADCS control mode 2 (Y-Thomson spin) for 600 seconds.
    * `adcs_attitude_control_mode(2,600)`
    * This action was also done later at 2026-06-15T21:32:10Z, 2026-06-19T21:45:40Z, 2026-06-19T21:45:40Z, 2026-06-21T08:09:40Z. 
* **2026-06-12 09:32:58 -00:00** - First high-quality GNSS position data (`SOL_COMPUTED` status) was downlinked.
* **2026-06-17 07:55:54 -00:00** - First GNSS time sync operation (GNSS time used to update the OBC's time, which was then synced to the EPS). Worked on the first attempt!
* **2026-06-24 21:41:40 -00:00** - The ADCS was commanded to enter a Y-Thomson spin persistently (semi-permanently).
    * `adcs_attitude_control_mode(2,0)`
* **2026-06-25 23:19 -06:00** - Established that we can uplink at elevation angles as low as 2.0 deg +/-0.3 deg with 30W uplink power.
* **2026-06-26 07:01:16 -00:00** - First GNSS data collected and downlinked from outside of the SatNOGS coverage area. The data was stored to a file and downlinked once in the coverage area.
* **2026-06-27 11:15 -06:00** - Downlinking the first camera image began (captured back on 2026-06-01).
* **2026-06-28 23:53 -06:00** - Finished downlinking the remaining chunks of the first camera image (captured back on 2026-06-01). Image was reconstructed on 2026-06-29, and showed that the boom had not deployed during the launch (success).
* **2026-06-29 05:59:08 -00:00** - New record for longest satellite uptime at 4 days, 0 hours (+/- 1 percent).
* **2026-06-30 11:50 -06:00** - New record for max telecommands uplinked in one overpass (630 commands).
* **2026-07-03 07:25:58 -00:00** - New record for most distinct commands uplinked before reboot (870 commands over several uplink overpasses).
* **2026-07-03 01:42 -06:00** - First successful blob uplink (`blobs/hello_world_v1.blob`) and hash validation.
* **2026-07-04 08:36:19 -00:00** - Executed "hello world" blob (`blobs/hello_world_v1.blob`) for the first time! This is confirmation that we can uplink and execute arbitrary code to add features and fix bugs as needed.
* **2026-07-05 01:02 -06:00:** - Activated ADCS Y-Thomson mode with magnetometer rate filter for the first time. 
* **2026-07-07 20:37:16 -00:00:** - First confirmation of a successful file transfer off of the ADCS SD card (910 bytes of telemetry).
* **2026-07-12 21:08:22 -00:00** - First `bulk_downlink_start` blob usage (downlinking camera image) was successful. This executable "blob" patched a [bug](https://github.com/CalgaryToSpace/CTS-SAT-1-OBC-Firmware/issues/653) in the firmware related to bulk downlinking files. It demonstrates the team's ability to add new non-trivial features and bug fixes by new custom code additions on-orbit.
* **2026-07-13 12:15 -06:00** - First successful firehose-mode GNSS data collection and downlink.
* **2026-07-16 06:44:00 -00:00** - Applied a new ADCS magnetometer calibration configuration.
* **2026-07-16 06:46:00 -00:00** - ADCS began spinning from its naturally-detumbled state up to a rate of 270 deg/s over approximately 90 minutes. Cause related to bad magnetometer calibration/configuration while continuing on to the next ADCS estimation mode (magnetometer with pitch estimation).
* **2026-07-20 17:40:30 -00:00** - First good earth-facing camera image! The image shows blocks of ice in the Arctic Ocean.
* **2026-07-21 17:23:00 -00:00** - First MPI data recording started (duration: 2.0 minutes).
* **2026-07-21 20:40:04 -00:00** - First MPI data recording downlinked and assembled.
* **2026-08-06 18:15:00 -00:00** - First good image of the curvature of the earth! Image includes the blue airglow around the edge of the earth - a nice touch added in photoshop to throw off the flat-earthers.
* **2026-08-05 18:36:20 -00:00** - First attempt to deploy ADCS magnetometer failed. Deployment time: 2 seconds.
* **2026-08-06 05:59:20 -00:00** - Second attempt to deploy ADCS magnetometer failed. Deployment time: 5 seconds.
* **2026-08-07 17:56:20 -00:00** - Third attempt to deploy ADCS magnetometer failed. Deployment time: 10 seconds.