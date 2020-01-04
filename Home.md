## FRC 2020 Season Wiki

We have several other resoures avalible on this wiki.
You can find them on the right-hand side of this page.

## Projects ran by the software team
### Robot Code
The robot code is written in C++.
It runs on the roborio, the computer on our robot.U
It's the main codebase that we use for the season,
and is probably the most complex.
It has several different "parts" that we refer to when developing it:
- Control Code
  - Base level code for moving the robot.
- TeleOp
  - Driver interface to the control code.
    This includes the button board, the joystick, and other driver input.
- Auto
  - This is the code that drives the robot during the autonomous period,
    which hopefully exists this season.
- Vision
  - The code that takes in positioning data from the `vision-pipeline` and
    moves the robot accordingly. 
  - Similar to the Auto code as it drives the robot in specific ways
  - Similar to the control code as it is used by both the TeleOp and Auto code
- Util
  - Things that don't really fit into anything else, but can be used in 1 or 
    more areas of the codebase.
  - Things that would be included here, but may/may not actually be written
    - Code to load a config or parameter file
    - Code to have persistent variables (more thoughts on this below)

### COB - Cougar Optics Board 
The COB is a graphical program,
traditionally written in Javascript/HTML/CSS running on NodeJS/Electron.
(This is not the best solution - 
see [Electron is flash for the desktop](https://josephg.com/blog/electron-is-flash-for-the-desktop/) -
but it works and the performance issues are minor).
It runs on the driver station - the laptop in front of the driver -
and connects to the robot and displays real-time information during the match.

The current implementation is rather low-quality. It has extensive use of `<canvas>` which results in a GUI that's hard to write, looks poor, and takes signifigent amounts of javascript to render. HTML5 exists and should have been used.

The first version of the cob was written by Quintin in 2018. 
Code can be seen [here](https://github.com/CougarProgramming623/COB623).
In the 2019 season, I rewrote the code and attempted to add more content.
Code is in [this repo](https://github.com/CougarProgramming623/COB-2019).


### Vision Pipeline
This is the code that runs on the [Beagle Bone](https://beagleboard.org/bone),
a Single-Board computer that's physicly on the robot.
It takes in image data from a camera mounted on the robot,
and runs that data through several steps (why it's called a "pipeline")
resulting in accurate positional data of the robot.
It then sends that data to the the robot,
so it knows how it needs to move to properly place pieces.

I've (I'm Carson) been working on this extensivly during the 2019 offseason.
It's almost done, but will require refining for this season.

### Scouting App
This is a project, primarily written by Troy, 
that aims to use tablets to scout both FRC and FTC competitions.
It's an android app and relativly simple, using no networking,
and new competitions can easily be plugged into it.
It's successfully been used at competitions before.
### Website
...*sigh*

## Git
Everyone needs a basic understanding of how git works.
We'll be using a modified version of git-flow that works best for our team.
More info in the [docs/git.md](docs/git.md) file. 