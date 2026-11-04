# GNSS Receiver
The GNSS System determines the position of the satellite and current UTC time.

**Model:** NovAtel OEM 719

## NovAtel OEM 719 Model Info

The flight model on-orbit has the following version info (fetched by `log versiona once`):
```
#VERSIONA,COM1,0,36.5,FREEWHEELING,2443,286277.218,02488000,3681,17402;2,GPSCARD,"FDNLNNCBEH","SERIAL_NUMBER_REDACTED","OEM719A-1.11-H","OM7MH0902RH0000","OM7BR0301RH0000","2024/Mar/18","14:35:39",OEM7FPGA,"","","","OMV070100RN0000","","",""
```

Decoded, these versions correspond to:

* **Model:** FDNLNNCBEH
    - **F**: GPS + GLONASS + Galileo + BeiDou
    - **D**: Dual-frequency
    - **N**: Single antenna (no dual-antenna activation)
    - **L**: Single Point + DGPS only (no PPP, no RTK)
    - **N**: No ALIGN heading
    - **N**: Unused/none
    - **C**: 100 Hz data rate
    - **B**: Base-station corrections + raw measurements output
    - **E**: Interference mitigation enabled
    - **H**: Likely high-speed, uncertain
* **Hardware Version:** OEM719A-1.11-H
* **Software Version:** OM7MH0902RH0000
* **Boot Version:** OM7BR0301RH0000
* **Compiled At:** 2024-03-18 14:35:39

Note that the engineering model is a different model than the flight model, and has different band tracking capabilities, as well as different default power consumption.

## Specifications

- Nominal power usage (measured, GNSS + LNA): 2.0 W

## DMC3 Daughterboard Connection

The DMC3 daughterboard hosts the GNSS receiver and the AX100 UHF transceiver.

The GNSS receiver is mounted on the backside of the DMC3 (the side with the protruding stack header pins). It connects via the 20-pin connector labelled "GPS".

The "GPS" connector's UART is configured to route to Connector P1.

## Antenna

Calian (formerly Tallysman) supplied a SSL990XF antenna, which connected to the GNSS receiver via an SMA-to-MCX cable.

Calian [proudly annouced](https://www.linkedin.com/feed/update/urn:li:activity:7460348966736601089/) the team's launch success.

### Antenna Specifications

* **Supported Bands:** GPS/QZSS-L1, GPS/QZSS-L2, GPS/QZSS-L5, QZSS-L6, GLONASS-G1, GLONASS-G2, GLONASS-G3, Galileo-E1, Galileo-E5b, Galileo-E6, BeiDou-B1, BeiDou-B2, BeiDou-B2a, BeiDou-B3, NavIC-L5, L-band correction services
* **Connector:** SMA female
* **Amplifier Gain:** 28 dB, 35 dB
* **Mass:** 88g

### Integration Details

* The antenna was glued to the "back" side of the satellite with 3M 2216 Gray Epoxy, near the deployable UHF radio antennas.
* The antenna is powered by a bias tee circuit from the GNSS receiver, which delivers power via the SMA port.
