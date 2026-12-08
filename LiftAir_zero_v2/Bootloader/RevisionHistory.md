# Revision History

# BOOTLOADER:

### v1.0.0:
* initial version

### v1.1.0:
* fix FW update

### v1.1.4:
- Add UTC start time to Bluetooth IGC preview
- add Thermal assistant for LZV2 & 3
- build before launch
- LZV2 HW changes
- reduce error piep duration from 10 to 5 sec
- Update automatic github workflow to only build needed submodules
- fix igc flight log sorting
- Rise HAL_GET_TICK prio to 3, to fix hangers
- first step for gps receiver maxm10
- ble filesystem nav command
- Bootloader double peep
- remove nrf update fw after update
- auto detect corrupted files on sdcard
- add GPS soft disable/enable
- fix config read on sdcard after fw update
- fix data migration on eeprom after updates
- fix stackoverflow when using ble config website
- no 15min autoshutdown when usb is connected
- Refactor: Move tasks to Helpers directory
- fix lzv2 production test
- lzv3 display kinda working
- lzv3 display integrated
- improove thermal assistant
- fix audio volume change beep delay
- fix fake buttonpress after statup while usb connected
- add LZV3 display animations
- faster ble disconnect detection
- rename Filesystem volume name
- apply filesysteme volume name to all products
- add heartbeat blinks to bootloader
- auto delete old IGCs when full
- automatic nrf fw recovery
- add nrf ble bootloader updater
- add ble bootloader query
- github auto push for bootloaders (main)
- peepVario Bootloader size improovement

### v1.2.0:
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

### v1.2.1:
- optional sensor snapshot logging
- add sensorlogging to capabilities
- update simulation to match new sensorlogging data
- Fix sensor log host tests without Matplotlib
- fix nrf transmit flow control
- Add Model typecheck to bootloader
- Add nrf bootloader update
- allow even higher baudrate for nrf module
- add reboot after bluetooth update
