# LiftAir zero v2 beta Firmware

### v1.0.0 _ 1:
* 


### v1.0.0 _ 1:
- add IGC log forwarding via ble
- add nrf ble module implementation to liftair zero v2
- ble add deticated command protocol set
- Merge branch 'main' of https://github.com/Basti3DB/peepVario-dev
- fix bootloader built issue
- fix Production test build issues
- fix test run
- add LZV2 to beta firmware upload
- also update manual upload, also only uplaod if tests run clean
- fix target folder

### v1.0.0 _ 2:
- remove unwanted default ble telemetry data
- Change hardcoded MagnetSensor orientation "flip"
- move BootloaderUpdater into LiftAirzeroV2 product (instead of separate FW needed)
- lower preamble pusle (nicer audio)
- Tune ESKF
- add experimental touch detection

### v1.0.0 _ 3:
- change the touch detection to double-press

### v1.0.0 _ 4:
- add a touch delay for double press

### v1.1.0 _ 1:
- fix crash at gps fix
- write correct IGC header

### v1.1.0 _ 2:
- fix crash at gps fix #2
- fix sensortask&audiotask crash


### v1.1.0 _ 3:
- fix production test fw

### v1.1.0 _ 4:
- IGC logger real 1Hz schedule & more robust
- add audio state: OFF to double press cycle & tests
- BLE: only start ble after main uc enables, with timeout of 5s

### v1.1.0 _ 5:
- ble version read

### v1.1.0 _ 6:
- more delay to ble version read
- add gpsfix to XCTOD protocol
- reduce ble telemetry to 250ms
- add config command GET_GPS_STATUS
- new igc list command (20 listings)

### v1.1.0 _ 7:
- commit rest of ble bugfixes

### v1.1.0 _ 8:
- better gps height parsing
- short delay in nrf update
- nrf build job - app only - combined image
- temp fix ble save tonecurve

### v1.1.0 _ 9:
- fix gps height not sending

### v1.1.0 _ 10:
- igc preview

### v1.1.0 _ 11:
- battery percent log
- BLE: change default route to 0xFFE0
- BL: add delay before sync byte
- bluetooth task cosmetic
- blink bootloader while trying to sync
- BLE: add WDG
- fix battery percent log
- fix error log battery write; more time for ble init 5sec
- LIFTAIR_ZERO_V3: ADD Display
- add display tests

### v1.1.0 _ 12:
- change display driver
- add mag correction

### v1.2.0 _ 1:
- move bluetooth stuff to separate submodule

### v1.2.0 _ 2:
- remove nrf from auto deploy
- verify nrf version read
- fix: nrf version read final

### v1.2.1 _ 1:
- fix: Calibration data saving on LZV2; fix: YAW eskf calculation; fix: USB init with SD Card

### v1.2.1 _ 2:
- fix: PV ble init (from beta version)

### v1.2.1 _ 3:
- Migrate user data

### v1.2.2 _ 1:
- Some IGC signing thoughts
- Change 3D view to Quaternion; some Orientation diagnostics
- new LZV2 version
- Add UTC start time to Bluetooth IGC preview

### v1.2.2 _ 2:
- add Thermal assistant for LZV2 & 3

### v1.2.2 _ 3:
- reduce error piep duration from 10 to 5 sec
- Update automatic github workflow to only build needed submodules
- fix igc flight log sorting

### v1.2.2 _ 4:
- Rise HAL_GET_TICK prio to 3, to fix hangers

### v1.2.2 _ 5:
- first step for gps receiver maxm10
- ble filesystem nav command
- Bootloader double peep
- remove nrf update fw after update
- auto detect corrupted files on sdcard
- add GPS soft disable/enable

### v1.2.3 _ 1:
- fix config read on sdcard after fw update
- fix data migration on eeprom after updates
- fix stackoverflow when using ble config website
- no 15min autoshutdown when usb is connected
- Refactor: Move tasks to Helpers directory

### v1.2.3 _ 2:
- fix lzv2 production test
- lzv3 display kinda working
- lzv3 display integrated
- improove thermal assistant

### v1.2.3 _ 3:
- fix audio volume change beep delay
- fix fake buttonpress after statup while usb connected
- add LZV3 display animations
- faster ble disconnect detection

### v1.2.3 _ 4:
- rename Filesystem volume name

### v1.2.4 _ 1:
- apply filesysteme volume name to all products

### v1.2.4 _ 2:
- add heartbeat blinks to bootloader
- auto delete old IGCs when full
- automatic nrf fw recovery
- add nrf ble bootloader updater
- add ble bootloader query
- github auto push for bootloaders (main)

### v1.2.5 _ 1:
- fix In-app-bootloader-updater
- update version numbers

### v1.2.5 _ 2:
- NEW PRODUCT: PV2
- update hw informations
- Fix GPS scheduling

### v1.2.5 _ 3:
- add flight durartion to igc log preview
- add PeepVario in-app-bootloader updater

### v1.3.0 _ 1:
- Fix portable ESKF regression and dependency-free BLE host tests

### v1.3.0 _ 2:
- add display audio volume animation
- wider max thermik circle radius for thermal assistant
- Enter Sleep mode in LZV2
- sleep timer for LZV3
- sleep timer for PV

### v1.3.0 _ 3:
- PV2: wdg feed to new tasks, integrate new ble module
- change config file header to LiftAir, remove calibration data from config file, if eeprom is available as storrage
- combine shared code across products
- reduce ram usage with moving config file only partly at one time
- remove duplicate files from combination

### v1.3.0 _ 4:
- reduce bootloader size check margin

### v1.4.0 _ 1:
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

### v1.4.0 _ 2:
- fix peepvario update ready response
- fix audio tone delay due to sensor delay

### v1.4.0 _ 3:
- add rtk tool calls
- fix#2 peepvario v2 update ready response

### v1.4.0 _ 4:
- faster BLE data transfer

### v1.4.0 _ 5:
- PV2 bootloader version v144
- enable IN-APP bootloader updater in PV2

### v1.4.0 _ 6:
- Fix sensor log host tests without Matplotlib

### v1.4.0 _ 7:
- fix nrf transmit flow control

### v1.4.1 _ 1:
- Add Model typecheck to bootloader
- Add nrf bootloader update
- allow even higher baudrate for nrf module

### v1.4.2 _ 1:
- add reboot after bluetooth update

### v1.5.0 _ 1:
- Build optimizer into simulator
- revert params for sim
- new audio generation (active harmonic depression)
- adapt audio dma for LZV2 products; reduce temperature reading rate from IMU; improove cpu load while waiting for SD card buisy; up minor versions for every product

### v1.5.0 _ 2:
- update tests

### v1.5.0 _ 3:
- PV2 BL: send ready ack multiple times
- PV2: fix update reset-power hold
