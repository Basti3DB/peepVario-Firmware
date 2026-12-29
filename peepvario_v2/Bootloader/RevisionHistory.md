# Revision History

# BOOTLOADER:

### v1.4.3:
* initial version

### v1.4.4:
* Fix update ready flag
### v1.4.5:
- optional sensor snapshot logging
- add sensorlogging to capabilities
- update simulation to match new sensorlogging data
- Fix sensor log host tests without Matplotlib
- fix nrf transmit flow control
- Add Model typecheck to bootloader
- Add nrf bootloader update
- allow even higher baudrate for nrf module
- add reboot after bluetooth update

### v1.4.6:
- Build optimizer into simulator
- revert params for sim
- new audio generation (active harmonic depression)
- adapt audio dma for LZV2 products; reduce temperature reading rate from IMU; improove cpu load while waiting for SD card buisy; up minor versions for every product
- lower audio improvements to 50Hz
- remove uneccessary CI builds from GH runner
- update tests
- PV2 BL: send ready ack multiple times
- PV2: fix update reset-power hold
- Bump PV1 bootloader version to 1.4.5
