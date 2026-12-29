# Revision History
R1

# Peep Vario Firmware

### v1.6.0:
* initial version
* combined code
### v1.7.0:
- add display audio volume animation
- wider max thermik circle radius for thermal assistant
- Enter Sleep mode in LZV2
- sleep timer for LZV3
- sleep timer for PV
- PV2: wdg feed to new tasks, integrate new ble module
- change config file header to LiftAir, remove calibration data from config file, if eeprom is available as storrage
- combine shared code across products
- reduce ram usage with moving config file only partly at one time
- remove duplicate files from combination
- reduce bootloader size check margin
- add PV2 to CD chain
- reduce USB task awake time, when not active
- reduce multiple audio calculations when not needed
- reduce display calculations
- improve BLE telemetry handling with interrupts, fix data transmits on PeepVario bluetooth modules
- reduce snapshot calculation of thermal estimator
- improve GPS UART RX
- Measrue µC sleep time
- opt out sleep time measure metric
- chore: bump firmware minor versions
- fix peepvario update ready response
- fix audio tone delay due to sensor delay
- add rtk tool calls
- fix#2 peepvario v2 update ready response
- faster BLE data transfer
- PV2 bootloader version v144
- enable IN-APP bootloader updater in PV2

### v1.7.1:
- optional sensor snapshot logging
- add sensorlogging to capabilities
- update simulation to match new sensorlogging data
- Fix sensor log host tests without Matplotlib
- fix nrf transmit flow control
- Add Model typecheck to bootloader
- Add nrf bootloader update
- allow even higher baudrate for nrf module
- add reboot after bluetooth update

### v1.8.0:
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
