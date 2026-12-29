# Peep Vario beta Firmware


### v1.7.0 _ 1:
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

### v1.7.0 _ 2:
- fix peepvario update ready response
- fix audio tone delay due to sensor delay

### v1.7.0 _ 3:
- add rtk tool calls
- fix#2 peepvario v2 update ready response

### v1.7.0 _ 4:
- faster BLE data transfer

### v1.7.0 _ 5:
- PV2 bootloader version v144
- enable IN-APP bootloader updater in PV2

### v1.7.0 _ 6:
- Fix sensor log host tests without Matplotlib

### v1.7.0 _ 7:
- fix nrf transmit flow control

### v1.7.1 _ 1:
- Add Model typecheck to bootloader
- Add nrf bootloader update
- allow even higher baudrate for nrf module

### v1.7.1 _ 2:
- add reboot after bluetooth update

### v1.8.0 _ 1:
- Build optimizer into simulator
- revert params for sim
- new audio generation (active harmonic depression)
- adapt audio dma for LZV2 products; reduce temperature reading rate from IMU; improove cpu load while waiting for SD card buisy; up minor versions for every product

### v1.8.0 _ 2:
- update tests

### v1.8.0 _ 3:
- PV2 BL: send ready ack multiple times
- PV2: fix update reset-power hold
