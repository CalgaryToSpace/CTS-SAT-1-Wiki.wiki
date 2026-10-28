# Electrical Power System (EPS)

CTS-SAT-1 uses a COTS EPS from ISISpace. The model is the Type C EPS.

The Electrical Power System collects and conditions power from solar panels, chargers its batteries, and distributes power to various subsystems.

Distribution channels are independently monitored (voltage) and are switchable.

## Connections

### Solar Panels to MPPT PCU Channels

The solar panels connect to the Power Conditioning Unit (PCU) of the EPS. The PCU has 4x separate Maximum Power Point Tracking (MPPT) channels, which map to 5x connectors on the EPS.

- MPPT CH0
    - Connected to in-house solar panels (3 separate 1U panels) via Harness 18 (chained)
    - EPS-side connector location: on face "opposite from the stack header"
    - EPS-side connector: J11_CH0
- MPPT CH1
    - Connected to 2U COTS Panel on the face "opposite the stack header" via Harness 4A
    - EPS-side connector location: right underneath solar panel on face "opposite from the stack header"
    - EPS-side connector: J11_CH1
- MPPT CH2
    - Connected to 2U COTS Panel on the Zenith face via Harness 4B
    - EPS-side connector location: on face "opposite from the stack header"
    - EPS-side connector: J11_CH2
- MPPT CH3 - Connector J303
    - Connected to 2U COTS Panel on the Nadir face via Harness 4C
    - EPS-side connector: J303
- MPPT CH3 - Connector J403
    - Connected to 2U COTS Panel on the Stack Header face via Harness 4D
    - EPS-side connector location: Connector on EPS located on Nadir face
    - EPS-side connector: J403

## See Also

  * [[Solar Panels|Solar Panels]]
  * [[Deployment Switches|Deployment Switches]]
  * [[OBC|Onboard Computer (OBC)]]
  * [Power Budget Spreadsheet](https://github.com/CalgaryToSpace/CTS-SAT-1-Wiki/wiki/Power-Budget)

