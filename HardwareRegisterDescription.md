# Goal of this site
On this page there are additional descriptions for software accessable registers within the hardware design.
If you read this page proper there should be no use to take a look into any hardware desgin files.
More abstract informations about all used hardware components can be found under
`/FPGA_Design/Garfield_Design/Garfield_system/Garfield_system.html`
The schematic within `Documentation/Schematic` give you informations about the physical connections outside of the FPGA.

# Components

### Garfield_ligthing

- this is a PIO QSYS component
- base addresses are generated when generating BSP

| **Bit**     | **Name** | **Access** | **Reset Value** | **Description** |
|:---------:|------|:--------:|:-------------:|-------------|
| `0`       |  LED_HL   |    RW    |      0       |   enable bit for light back left          |
| `1`       |  LED_HR  |     RW   |    0         |       enable bit for light back right      |
| `2`       |  LED_VL   |   RW|         0    |       enable bit for light front left       |
| `3`       |  LED_VR    |     RW   |       0      |      enable bit for light front right       |
| `7 ... 4` |   not accessable   |       - |      -       |    -         |
