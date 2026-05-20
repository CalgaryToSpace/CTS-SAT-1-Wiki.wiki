# AX100 UHF Transceiver 

The AX100 UHF (Ultra-High Frequency) Transceiver handles telecommands.

## Configuration

A copy of the AX100's configuration, as launched (with the HMAC key redacted), is available [in the CTS-SAT-1-Ground-Station repository's docs, at `docs/AX100_Config_Dump.txt`](https://github.com/CalgaryToSpace/CTS-SAT-1-Ground-Station/blob/c1124aea18180a7c65bad296339b31d21064e1de/docs/AX100_Config_Dump.txt).

## DMC3 Daughterboard Connection

The DMC3 daughterboard hosts the GNSS receiver and the AX100 UHF transceiver.

The AX100 transceiver is mounted on the top-side of the DMC3 (the side with the stack header sockets). It connects via the X2 connector (spring-loaded).

The AX100 interfaces with the OBC via I2C, via the Stack Header pins H1-41 and H1-43 (for downlink). The AX100 also interfaces with the OBC via UART (KISS framing) for uplink.

## Review

The following is an opinionated review of the AX100 transceiver, pertaining to its integration into CTS-SAT-1.

### Pros

* Well-established, flight-proven, reliable cubesat transceiver
* Small size
* Power-efficient
* Ready-to-use SatNOGS integration via `gr_satellites`, so beacons get picked up by SatNOGS without any significant SatNOGS configuration
* Built-in ping functionality (useful in case the Onboard Computer is a brick)
* Built-in reconfiguration over-the-air
* Space safety features like watchdogs, backup configurations, etc.

### Cons

* Limited "Getting Started"/"Integration Example" documentation made the first steps with it challenging
* CTS-SAT-1 did not require the over-complicated and largely unused network layer ("CubeSat Space Protocol").
    * CTS-SAT-1 elected for an architecture where the OBC acts as the central node, whereas CSP is designed such that the radio can communicate directly with other subsystems via CSP.
* Closed-source
* Expensive, compared to equivalent non-space-rated systems.
* AX100 has undergone several design and configuration revisions (i.e., the default/recommended settings on the AX100 have changed over time), making a lot of old documentation about the AX100 only partially relevant, or even misleading. For example, the paper 10.2514/6.2016-5719 discusses AX25 framing in-depth; AX25 framing is no longer a recommended mode of AX100 operation.
* The AX100 uses HMAC authentication, which requires that the private key is held on both the ground station and on the satellite.
    * A better approach would be authentication via a _digital signature_, using asymmetric (public-key) cryptography (e.g., Ed25519). Such an option allows having a public key on the satellite, and a secret private key only stored on the ground station. Using a proper digital signature approach would allow for the entire AX100's configuration to be securely shared publicly, without any redactions, and would allow broader auditing of the AX100's configuration.
* The AX100 lacks [replay attack](https://en.wikipedia.org/wiki/Relay_attack) prevention, which was implemented as an option in the CTS-SAT-1 firmware (via the optional "unique tssent" feature).
