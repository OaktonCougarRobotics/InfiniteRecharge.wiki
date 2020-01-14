# Things that need to be done
## Control Code
#### Drive Base:
- Motors: 1 for each of the 4 wheels
- Field/Robotic Oriented Drive (Only Tele, can use a joystick passed in)
- Velocity Drive (for all driving?)
- Drive to Position
- Rotate to Angle
- Undrifter: locking robot angle by adjusting while driving?
#### Intake:
- Motors: Ball Scoop, Convayer
- Deploy intake/stop intake
#### Shooter:
- Motors: Loading Wheel, Fly Wheel
- Spin up flywheel to X RPM (encoders)
- Spin up the flywheel to shoot [distance]
- Shoot 1
- Shoot Until empty
#### Climb:
- Motors: Left, Right
- Deploy arm (one time event? do we need a lock?)
- Climb (pull on both motors, should be a when-button-pushed)
- Adjust X inches (if climb is running, stop one motor, otherwise, start the other. if negative, move to the left)
- Get bar angle
- Auto adjust (still should be a while-held-button?)
#### Color Wheel:
- Deploy the "turner"
- Rotate wheel X degrees
- Get the color
- Rotate to a color
- Rotate 4 rotations
#### Lights
- Has specifically named methods to make calling code look nice
- Not a Subsystem
## Util
#### Robot ID manager
- MAC -> motor IDs
#### Persistent Storage
- Uses a human-readable file that's checked into git
- 
## Teleop
- OI
  - Has buttons and mappings, but no functionality
## Auto
- Uses control code to drive the robot
- Should be as configurable as possible
## Cob
- Needs to have important telemetry data
- "Testing" and "Competition" Modes?
- Large visual cues
- Controls auto
## 