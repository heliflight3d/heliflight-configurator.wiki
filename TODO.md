# To Do List for HeliFlight Configurator 10.7.x

This is a list of items that urgently need attention in Heliflight Configurator.

This Heliflight Configurator was recently forked from BF Configurator 10.7.1, and most
things are still more compatible with Betaflight than Heliflight.

The adaptation work should start with removing all features that do not exist
in Heliflight.

Another large chunk of work is to replace Betaflight name and images/logos
with the Heliflight equivalents.


## Features to be removed

- All camera related features
  - VTX tab and all references to VTX config
  - FpvCamAngle
  - TRAMP
  - SMARTAUDIO
  - GIMBAL
  - CAMSTAB
  - RCDEVICE

- ANTI_GRAVITY
- LAUNCH CONTROL
- TRANSPONDER
- DASHBOARD
- FEATURE_3D
- RUNAWAY_TAKEOFF
- YAW_SPIN_RECOVERY
- INTEGRATED_YAW
- CRASH_RECOVERY
- THROTTLE_BOOST
- THROTTLE_CORRECTION
- DYN_IDLE
- AIRMODE
- D_MIN
- TPA_MODE
- Yaw PID integral boost
- level_race_mode
- Turtle mode


## Changes vs. Configurator Tabs

### Setup

- ~~Always show heli image - we need a model and likely an upgrade to three.js~~
- Replace Donald Duck with Henry Helicopter
- Add a button to enable Mass Storage mode
- Eventually:
  - Add a button for heli config wizard
  - Add cell count and battery type field (LiPo / Li-Ion), informational but useful for volt per cell telemetry

### Ports

Mostly ok.

### Configuration

- ~~Remove Mixer box~~
- ~~Remove MOTOR_STOP in ESC/Motor Features~~
- ~~Put Craft Name on the top~~
- ~~Remove Camera box~~
- Match features with the firmware
  - ~~Remove SERVO_TILT~~
  - ~~Remove DISPLAY~~
  - ~~Remove CHANNEL_FORWARDING~~
  - ~~Remove AIRMODE~~
  - Add FREQ_SENSOR
  - Add RPM_FILTER
- ~~Remove 3D mode box~~
- Beeper Configuration:
  - ~~Remove CRASH_FLIP~~
  - ~~Remove CAM_CONNECTION_OPEN~~
  - ~~Remove CAM_CONNECTION_CLOSE~~
- Motor poles: Add field for second motor

### Power & Battery

Mostly ok.

### Failsafe

Mostly ok.

### PID Tuning

- PID Profile Settings
  - PID Controller Settings
    - ~~Remove Cell Count in Motor Output~~
    - ~~Remove Throttle Boost~~
    - ~~Remove Dynamic Idle Value~~
    - ~~Remove Vbat PID Compensation~~
    - ~~Remove Integrated Yaw~~
    - ~~Remove D Min~~
    - ~~Remove Anti Gravity~~
- Filter Settings
  - Remove Gyro RPM Filter box
  - Add Advnaced Gyro RPM Filter box


### Receiver

- ~~Remove 3D Throttle Deadband~~

- Preview: Donald Duck...


### Modes

- Mostly ok


### Adjustments

- Check channel assignment
- Remove OSD Profile Selection

### Servos

- Remove channel forwarding boxes
- Add Frequency limit parameter
- Add servo trim parameter
- Change rate from -100..100 to -1000..1000
- Change the rate dropdown to a number entry field with up/down arrows
- Add a checkbox for reversal (instead of dropdown)
- Move into Motors tab

### Motors

- Show motor output on the graph
- Add another graph for servo output
- Show max 2 motors
- Show 8 servos
- Add servo override (just like motors)
- Move the Arming box separate
- Split Arming and motor and servo control into separate toggles
  - Arming toggle allows arming the heli while the configurator is connected
  - Motor control toggle allows controlling the motors when the heli is not armed
  - Servo control toggle allows controlling the servos when the heli is not armed
- Add servo config from Servos tab


### Video Transmitter

- ~~Remove the Tab~~


### Sensors

Mostly ok.


### Tethered Logging

Mostly Ok


### Blackbox

- Fix the debug mode names (see firmware build/debug.h)


### CLI

Mostly ok.


## Changes / New Features

- All reference to Betaflight removed or changed to HeliFlight
- Access to Heliflight online firmware files 
- RPM-filter config
- Governor config
- Swashplate config
- Heli setup procedure - this needs more planning
- Swash leveling procedure using P.I's technique: https://www.youtube.com/watch?v=fGcu8SjIab4
> -   Collective tab should have a field to input measured blade length (bolt hole to tip)
> -   Collective tab should have a field to input maximum desired collective pitch
> -   Collective tab should then calculate blade deflection measurement between blade tips for both the maximum desired collective and a "reference" collective setting (perhaps 8 degrees?)
> -   Collective tab should have two sliders that the user can adjust:  one slider will set maximum collective, the other will adjust reference collective  (TBD what these sliders will adjust in the settings.... probably mixscale for one and ??? for the other).