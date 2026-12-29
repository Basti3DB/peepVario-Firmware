# Peep Vario beta Firmware

### v1.0.0 _ 1:
* 
### v1.2.1 _ UART_BINARY:
* 
### v1.2.6 _ 2:
* 
### v1.2.6 _ ESKF_fasterBiasEstimate:
* 
### v1.2.11 _ lowPower_bugTakeoff:
* 
### v1.2.12 _ HWoutputs:
* 
### v1.2.12 _ HWoutputs_3:
* 
### v1.2.13 _ HWoutputs_2:
* 
### v1.2.13 _ ringubffer:
* 

### v1.3.4 _ 1:
* 
### v1.3.4 _ 2:
* fix auto revision. Focused on CI automation.

### v1.3.4 _ 3:
* add audio volume LOW. Focused on application behavior, configuration handling, task scheduling and runtime behavior.

### v1.3.4 _ 4:
* fix landing thresholds, adjust eskf. Focused on sensor fusion and processing, task scheduling and runtime behavior.

### v1.3.4 _ 5:
- add BLE config capabilities
- change tonecurve standart to xc tracer default
- edit auto obeta commit - include all commit msg of push

### v1.3.4 _ 6:
- change tonecurve preset2 name to sniffer
- refactor configserializer
- remove igc key
- lower battery beeps f
- even lower battery beeps f

### v1.3.4 _ 7:
- add audio volume control with >1 sec long press

### v1.3.4 _ 8:
- fix production build

### v1.3.4 _ 9:
- fix test framework
- manual takeoff detection double press, tripple press is calibration

### v1.3.4 _ 10:
- set low volume pwm duty to 1

### v1.3.4 _ 11:
- change default othresholdpreset to standard

### v1.3.4 _ 12:
- add logo
- add baro pseudo vertical speed
- tune eskf accel bias estimate

### v1.3.4 _ 13:
- tune eskf gyro bias estimate

### v1.3.4 _ 14:
- tune eskf

### v1.3.4 _ 15:
- fix takeoff threshold range

### v1.3.4 _ 16:
- change order of presets

### v1.3.5 _ 1:
- VERSION 1 3 5, Implement new Piezo driver Add proper LaTeX Manuals
- add new configparameter: userStorage
- new audio output not working... remove some overhead to fit in flash

### v1.3.5 _ 2:
- fix system.userstorrage

### v1.3.5 _ 3:
- Ignore button long press on startup
- Better error handling (more retries) - auto shutdown
- fix error auto shutdown
- more toleroant landing detection

### v1.3.5 _ 4:
- NOT WORKING
- bugfix: volume change with device was not saving
- better landing, better eskf

### v1.3.5 _ 5:
- NOT WORKING
- adjust SNIFFER preset

### v1.3.5 _ 6:
- restore working eskf params
- try Audio PWM Sine
- add nice built statistics

### v1.3.5 _ 7:
- new eskf parameters

### v1.3.5 _ 8:
- add simulation run as TestCase
- fix simulation again
- new eskf parameters

### v1.3.5 _ 9:
- add tripple press for manual landing
- and fix simulation test case

### v1.3.5 _ 10:
- same as (9)
- test website cache refresh

### v1.3.5 _ 11:
- new eskf parameters

### v1.3.5 _ 12:
- new eskf parameters; fixed landing detection (10s)

### v1.3.5 _ 13:
- new button gestures: Double press: Changes volume. Triple press: Triggers manual takeoff (before flight) or manual landing (during flight). Long press (1s): Enters heading lock mode (with a short beep after 1s for feedback). Single short press when heading lock active: Exits heading lock.

### v1.4.1 _ 1:
- VERSION 1 4 0
- VERSION 1 4 1

### v1.4.1 _ 2:
- try different Audio modulation

### v1.4.1 _ 3:
- work on liftair user manual
- try different Audio modulation 2
- FIX: use new tone after threshold is reached

### v1.4.1 _ 4:
- fix: beep mixup of fast buttonpresses

### v1.4.1 _ 5:
- change volume name of usb device
- BL version 1 3 0 - new usb volume name
- huge audio improovements
- add landing beep
- bugfix: landing detection state transition

### v1.4.1 _ 6:
- add separate 1s button press confirmation beep
- BL verison 1 4 0 audio improvements
- 1s button press, shorter play time

### v1.5.1 _ 1:
- Version 1 5 0 -> 1 5 1 now working
- try new eskf parameters (higher bias estimate)

### v1.5.1 _ 2:
- More tolerant landing detection
- update github pages

### v1.5.1 _ 3:
- try new eskf parameters (changed expected noise)

### v1.5.1 _ 4:
- try new eskf parameters (lower baro noise)

### v1.5.1 _ 5:
- intital setup for LiftAir_zero_v2
- add to cmake

### v1.5.1 _ 6:
- add EEPROM to HardwareFactory
- wire IGC log to SD card
- add SW update flow diagram
- add UML
- fix uml compiler
- add new pins to Liftairzerov2 product
- change uml

### v1.5.1 _ 7:
- update uml
- add heartbeat to bootloaderupdater
- refactor Bootloader updater make all paths relative
- apply same blu to liftairzerov2
- refactor Production Test
- add eeprom to test
- add simulation outputs to git ignore
- Add UTC timestamp to SD igc log
- make dataflow uml
- tune ESKF

### v1.5.1 _ 8:
- create interface class for bluetooth device
- remove additional audio velocity filter, which caused delay
- lower direct fire threshold

### v1.5.1 _ 9:
- add IGC log forwarding via ble
- add nrf ble module implementation to liftair zero v2
- Merge branch 'main' of https://github.com/Basti3DB/peepVario-dev

### v1.5.1 _ 10:
- fix bootloader built issue
- fix Production test build issues
- fix test run
- add LZV2 to beta firmware upload
- also update manual upload, also only uplaod if tests run clean

### v1.5.1 _ 11:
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

### v1.5.1 _ 12:
- remove unwanted default ble telemetry data
- Change hardcoded MagnetSensor orientation "flip"
- move BootloaderUpdater into LiftAirzeroV2 product (instead of separate FW needed)
- lower preamble pusle (nicer audio)
- Tune ESKF
- add experimental touch detection

### v1.5.1 _ 13:
- change the touch detection to double-press

### v1.5.1 _ 14:
- add a touch delay for double press

### v1.5.3 _ 1:
- more reliable takeoff detection (altitude based)

### v1.5.3 _ 2:
- fix production test fw

### v1.5.3 _ 3:
- IGC logger real 1Hz schedule & more robust
- add audio state: OFF to double press cycle & tests
- BLE: only start ble after main uc enables, with timeout of 5s

### v1.5.3 _ 4:
- ble version read

### v1.5.3 _ 5:
- more delay to ble version read
- add gpsfix to XCTOD protocol
- reduce ble telemetry to 250ms
- add config command GET_GPS_STATUS
- new igc list command (20 listings)

### v1.5.3 _ 6:
- add utc time to gps poll
- delay ble init 3 seconds
- add 3D view via ble
- gps status: snr per satellite

### v1.5.3 _ 7:
- commit rest of ble bugfixes

### v1.5.3 _ 8:
- better gps height parsing
- short delay in nrf update
- nrf build job - app only - combined image
- temp fix ble save tonecurve

### v1.5.3 _ 9:
- fix gps height not sending

### v1.5.3 _ 10:
- igc preview

### v1.5.3 _ 11:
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

### v1.5.3 _ 12:
- change display driver
- add mag correction

### v1.5.3 _ 13:
- move bluetooth stuff to separate submodule

### v1.5.3 _ 14:
- remove nrf from auto deploy
- verify nrf version read
- fix: nrf version read final

### v1.5.3 _ 15:
- fix: Calibration data saving on LZV2; fix: YAW eskf calculation; fix: USB init with SD Card

### v1.5.4 _ 1:
- fix: PV ble init (from beta version)

### v1.5.5 _ 1:
- Migrate user data

### v1.5.5 _ 2:
- Some IGC signing thoughts
- Change 3D view to Quaternion; some Orientation diagnostics
- new LZV2 version
- Add UTC start time to Bluetooth IGC preview

### v1.5.5 _ 3:
- add Thermal assistant for LZV2 & 3

### v1.5.5 _ 4:
- reduce error piep duration from 10 to 5 sec
- Update automatic github workflow to only build needed submodules
- fix igc flight log sorting

### v1.5.5 _ 5:
- Rise HAL_GET_TICK prio to 3, to fix hangers

### v1.5.5 _ 6:
- first step for gps receiver maxm10
- ble filesystem nav command
- Bootloader double peep
- remove nrf update fw after update
- auto detect corrupted files on sdcard
- add GPS soft disable/enable

### v1.5.5 _ 7:
- fix config read on sdcard after fw update
- fix data migration on eeprom after updates
- fix stackoverflow when using ble config website
- no 15min autoshutdown when usb is connected
- Refactor: Move tasks to Helpers directory

### v1.5.5 _ 8:
- fix lzv2 production test
- lzv3 display kinda working
- lzv3 display integrated
- improove thermal assistant

### v1.5.5 _ 9:
- fix audio volume change beep delay
- fix fake buttonpress after statup while usb connected
- add LZV3 display animations
- faster ble disconnect detection

### v1.5.5 _ 10:
- rename Filesystem volume name

### v1.5.6 _ 1:
- apply filesysteme volume name to all products

### v1.5.6 _ 2:
- add heartbeat blinks to bootloader
- auto delete old IGCs when full
- automatic nrf fw recovery
- add nrf ble bootloader updater
- add ble bootloader query
- github auto push for bootloaders (main)

### v1.5.6 _ 3:
- peepVario Bootloader size improovement

### v1.5.6 _ 4:
- fix In-app-bootloader-updater
- update version numbers

### v1.5.6 _ 5:
- NEW PRODUCT: PV2
- update hw informations
- Fix GPS scheduling

### v1.6.0 _ 1:
- add flight durartion to igc log preview
- add PeepVario in-app-bootloader updater

### v1.7.0 _ 1:
- Fix portable ESKF regression and dependency-free BLE host tests

### v1.7.0 _ 2:
- add display audio volume animation
- wider max thermik circle radius for thermal assistant
- Enter Sleep mode in LZV2
- sleep timer for LZV3
- sleep timer for PV

### v1.7.0 _ 3:
- PV2: wdg feed to new tasks, integrate new ble module
- change config file header to LiftAir, remove calibration data from config file, if eeprom is available as storrage
- combine shared code across products
- reduce ram usage with moving config file only partly at one time
- remove duplicate files from combination

### v1.7.0 _ 4:
- reduce bootloader size check margin

### v1.8.0 _ 1:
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

### v1.8.0 _ 2:
- fix peepvario update ready response
- fix audio tone delay due to sensor delay

### v1.8.0 _ 3:
- add rtk tool calls
- fix#2 peepvario v2 update ready response

### v1.8.0 _ 4:
- faster BLE data transfer

### v1.8.0 _ 5:
- PV2 bootloader version v144
- enable IN-APP bootloader updater in PV2

### v1.8.0 _ 6:
- Fix sensor log host tests without Matplotlib

### v1.8.0 _ 7:
- fix nrf transmit flow control

### v1.8.0 _ 8:
- Add Model typecheck to bootloader
- Add nrf bootloader update
- allow even higher baudrate for nrf module

### v1.8.0 _ 9:
- add reboot after bluetooth update

### v1.9.0 _ 1:
- Build optimizer into simulator
- revert params for sim
- new audio generation (active harmonic depression)
- adapt audio dma for LZV2 products; reduce temperature reading rate from IMU; improove cpu load while waiting for SD card buisy; up minor versions for every product

### v1.9.0 _ 2:
- update tests

### v1.9.0 _ 3:
- PV2 BL: send ready ack multiple times
- PV2: fix update reset-power hold

### v1.9.0 _ 4:
- Bump PV1 bootloader version to 1.4.5
