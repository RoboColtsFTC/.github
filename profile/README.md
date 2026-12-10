![RoboColts #15358 and CyberColts #31124 — FIRST Tech Challenge](banner.svg)

# RoboColts FTC 🐎🤖

We are the **RoboColts (#15358)** and **CyberColts (#31124)**, *FIRST*® Tech Challenge (FTC) robotics teams. This organization holds our robot code from each competition season. Every season repo is a fork of the official [FTC Robot Controller SDK](https://github.com/FIRST-Tech-Challenge/FtcRobotController), with all of our team code in `TeamCode/`.

## Season repositories

| Season | Repository | Robot highlights |
|---|---|---|
| **2026–2027 · BIOBUZZ** | [BIOBUZZ](https://github.com/RoboColtsFTC/BIOBUZZ) | Current season. Builds on the DECODE design: spindexer, dual-flywheel launcher with a shot table and shot logging, AprilTag localization, beam-break sensing, and Red/Blue launch, angle and park autos. |
| **2025–2026 · DECODE** | [DECODE](https://github.com/RoboColtsFTC/DECODE) | Intakes GREEN/PURPLE artifacts, stores three in a rotating **spindexer**, sorts them by color with a three-sensor voter, and fires them from a dual-flywheel **launcher**. AprilTag auto-aim, Obelisk code reading, and goBILDA Pinpoint odometry. |
| **2024–2025 · INTO THE DEEP** | [IntoTheDeep](https://github.com/RoboColtsFTC/IntoTheDeep) | Modular `Robot` class with **Arm** and **Climber** subsystems, Road Runner autonomous with three-dead-wheel odometry, and field-centric TeleOp driving through FTCLib. |
| **2023–2024 · CENTERSTAGE** | [CENTERSTAGE](https://github.com/RoboColtsFTC/CENTERSTAGE) | Drivetrain, manipulator (intake/lift/score), climber, and camera-based **vision** for autonomous, all driven through a central `Robot` class. |

**Documentation:** [docs](https://github.com/RoboColtsFTC/docs) is our shared, season-independent guide: getting started, PID control, Road Runner, vision, hardware, and team process.

**Tools:** [RRPathGen](https://github.com/RoboColtsFTC/RRPathGen) holds Road Runner path-generation tooling for planning autonomous routes.

## How our code is organized

The code has followed the same pattern every season, so it is easy to move from one year's repo to the next:

- **One `Robot` class** owns every subsystem. OpModes create a `Robot`, choose which subsystems to enable, and call it once per loop.
- **TeleOp**: `BlueTeleop` / `RedTeleop` (alliance-aware, field-centric mecanum driving).
- **Autonomous**: [Road Runner 1.0](https://rr.brott.dev/) action-based trajectories, planned and previewed in **MeepMeep** before running on the robot.
- **Bench tests**: small single-purpose OpModes for tuning each motor, servo and sensor.

### Tech stack

- Java + Android Studio, on the FTC SDK
- [Road Runner](https://rr.brott.dev/) for motion planning and localization
- [FTCLib](https://docs.ftclib.org/ftclib) for PID control and mecanum kinematics
- FTC **VisionPortal** for AprilTag detection
- goBILDA Pinpoint and dead-wheel odometry
- [FTC Dashboard](https://acmerobotics.github.io/ftc-dashboard/) for live tuning and telemetry

## Getting started (new team members)

> 📚 **Start with the [RoboColts docs](https://github.com/RoboColtsFTC/docs)**: setup guides, Java learning resources, and programming guides that apply to every season.

1. Install the latest [Android Studio](https://developer.android.com/studio).
2. Clone the current season's repo:
   ```bash
   git clone https://github.com/RoboColtsFTC/BIOBUZZ.git
   ```
3. Open the project folder in Android Studio and let Gradle sync.
4. Team code is in `TeamCode/src/main/java/org/firstinspires/ftc/teamcode`. Read the `readme.md` there first: it covers the architecture, package map, OpModes and hardware configuration.
5. Connect to the Control Hub and press **Run** to deploy.

Past season repos all have a code manual in their README, useful as a reference for how earlier robots worked.

## Learn more about FTC

- [FIRST Tech Challenge](https://www.firstinspires.org/robotics/ftc)
- [FTC Docs](https://ftc-docs.firstinspires.org/)
- [Game Manual 0](https://gm0.org/) — the community guide to FTC
