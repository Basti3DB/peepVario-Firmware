# Revision History
R1

# Peep Vario Firmware

### v1.0.0:
* DFU working
* USB configured as: COM
* General structure working, but can be optimized
* Cloud-fly mode: Gyro-YAW
* sometimes boots into error -> just try it a few times

###  	v1.0.1:
* USB configured as: Mass storage
* Show software version in config file

###  	v1.0.2:
* Show also Serial Number in config file
* fixed: baro init error (-> need HW change)
* Bluetooth (BLE) working, supported protocols are: LXWP0, LK8EX1
* fixed: config file read
* Takeoff detection
* Battery monitoring
* Cloud-fly mode: Integrate Roll angle
* Better Vario Tone (no frequency changes during beep)
* fixed: no tone playing before and after button press \& no tone after switching off sound
* 1 Second button hold for power on
* Longer Calibration-window time

###  	v1.0.3:
* Bluetooth: add XCTrack raw temperature
*            change LK8EX1 to send battery percent instead of voltage

###  	v1.0.4:
* Add 3 axis magnet sensor to Sensorfusion -> 9 DOF
* Add landing detection
* always update sw version in config file
* easy import for xc-tracer audio file in config
* fix: MAC-OS usb mode
* fix: no audio (vario) tones while calibrating

### v1.1.0:
* Firmware updates via USB -> drag\&drop
* Add separate Bootloader

###  	v1.1.1:
* -> new bootloader (only bootloader mode when button press <1s \& usb is connected)
* fix: MAC-OS usb mode

###  	v1.1.2:
* ONLY works with Bootloader >v102
* try fix: MAC-OS usb mode

###  	v1.1.3:
* add tone curve presets
* add audio threshold presets
* add tone feedback when usb is connected
* change accel scale to 8g and gyro to 500dps (was clipping before)
* add Kalman accel bias estimate
* add Kalman adaptive accel noise scale
* tune Kalman parameters
* remove adaptive scaling in orientation filter
* adapt Kalman to use different sensor data rates in future

###  	v1.2.1:
* Implemented a fully ESKF for Sensor fusion
* usb on macos still buggy

###  	v1.2.3:
* changed oconfig file save format in flash (now binary)
* removed unused kalman parameters
* Tuned ESKF parameters
* Add g-force to XCTOD protocol
* add ble webconfig support
* ble firmwareupdate

###  	v1.2.4:
* add shutdown via ble
* fix website connect on first try
* disabled: load default config all the time

###  	v1.2.5:
* read serial number from OTP (one time programmable)
* read hardware revision from OTP (one time programmable)
* Send both via ble to website

###  	v1.2.6:
* tune ESKF
* better audio output
* remove debug values in config file
* fix vario run after website disconnect
* add watchdog supervison
* add beep on website connect

###  	v1.2.7:
* add tone simulator via website
* fix tonecurve save 
* fix audio (sinkrates)
* fix ble name

###  	v1.2.8:
* add auto-shutdown (after 15 minutes)
* tune ESKF
* add Bootloader version to config
* fix landing detection

###  	v1.2.9:
* fix battery use real LiPo curve
* change BLE name to "...-cfg" -> without for XCTrack
* fix Bluetooth startup time
* fix default tone profile

###  	v1.2.10:
* better landing & takeoff detection
* add Bluetooth auto shutdown after 5 minutes to save power
* add BLE config command: GET SN

###  	v1.2.11:
* BUG: takeoff detection not working
* reduce battery read to 10 minutes
* save and load bias estimates of eskf

###  	v1.2.12:
* Tripple press = manual takeoff detection
* change default takeoff threshold to 2m/s
* fix tonepoint parser
* fix eskf bias save

###  	v1.2.13:
* bugfix: audio queue delay
* tune ESKF parameters
* new tonecurve defaults

###  	v1.3.0:
* ESKF use mag sensor
* new startup/shutdown melody
* new calibration sucess beep
* bugfix: config parsing case insensitive

###  	v1.3.1:
* add blinky LED
* add flight statistics
* fix auto shutdown

###  	v1.3.2:
* start calibration via website
* change default BLE name to "LiftAir" + SerialNumber

###  	v1.3.3:
* tune ESKF parameters
* tune audio lowpass filter (faster)
* add: high vertical velocity delta overwrite current audio
* BLE: XTOD add 3 - vertical velocity

###  	v1.3.4:
* add: Audio volume mode "LOW"
* add: Audio volume change with >1s press
* better Takeoff & Landing detection
* add: Manual Takeoff overwrite -> double press
* tune ESKF parameters
* new tone presets & correct order
* Reduce battery percentage beep frequency

###  	v1.4.0:
* Vario working well :)
* changed: Button gestures -> read manual
* * double press: Volume change
* * tripple press: manual takeoff/landing
* * 1s long press: enter heading lock
* * short press: exit heading lock
* changed: SNIFFER audio preset
* fix: save volume after changing
* add: Firmware info (release/beta)

###  	v1.5.0:
* huge audio improvements
* add: Audio feedback for landing detection
* fix: double press audio feedback
* fix: tone mixup at new audio tone
* fix: 1s press indication

###  	v1.5.1:
* Sensor algorithmus improvements
* better automatic landing detection
* small audio improvements

###  	v1.5.2:
* add experimental "touch" detection

### v1.5.3:
- move bluetooth stuff to separate submodule

### v1.5.4:
- fix: PV ble init (from beta version)

### v1.5.5:
- Migrate user data
- Some IGC signing thoughts
- Change 3D view to Quaternion; some Orientation diagnostics
- new LZV2 version

### v1.5.6:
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

### v1.6.0:
- NEW PRODUCT: PV2
- update hw informations
- Fix GPS scheduling
- add flight durartion to igc log preview
- add PeepVario in-app-bootloader updater

### v1.7.0:
- Fix portable ESKF regression and dependency-free BLE host tests

### v1.8.0:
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

### v1.9.0:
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
