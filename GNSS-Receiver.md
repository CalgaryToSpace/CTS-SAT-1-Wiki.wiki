# GNSS Receiver
The GNSS System determines the position of the satellite and current UTC time.

**Model:** NovAtel OEM 719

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
