# Smart Parking System

A university group project connecting an Arduino sensor node, a Java TCP server and an Android app to display parking-space availability.

**[Watch the course-project demonstration](https://youtu.be/16W3iPdV-Gw)**

The demonstration covers the wider course project. This repository contains the parking sensor node, relay server and Android client. Robot-car firmware and a working server-side route for car or gate commands are not included.

## Features

- Reads four photoresistors to detect occupied parking spaces.
- Updates four digital indicator outputs according to sensor readings.
- Sends one line of JSON per parking space over an Ethernet TCP connection.
- Acknowledges sensor messages and forwards them to an Android client.
- Displays parking availability using Kotlin, Jetpack Compose and a ViewModel.
- Includes an experimental drive screen and a gate button; the included server does not process those commands.

## Architecture

```text
Four photoresistors
        |
Arduino + Ethernet
        |  JSON lines; receives "ok" acknowledgements
        v
Java TCP server :8887
        |  forwards sensor messages
        v
Android app (Kotlin / Jetpack Compose)
```

The server assigns roles by connection order: **the sensor node must connect first, then the Android app**. It supports one sensor connection and one phone connection per run.

The Arduino sends four status messages approximately once per second, plus acknowledgement wait time. The app collects four messages before updating the displayed list.

Example sensor message:

```json
{"id": 1,"isOccupied": true}
```

## Technologies

| Component | Technologies |
| --- | --- |
| Android client | Kotlin, Jetpack Compose, ViewModel, coroutines, Gson, TCP sockets |
| Relay server | Java, ServerSocket, line-based TCP communication |
| Sensor node | Arduino C++, SPI, Ethernet library, analog and digital I/O |
| Android build | Gradle 8.11.1, Android Gradle Plugin 8.9.1, Kotlin 2.0.21 |

## Repository structure

```text
android-client/                       Android Studio / Gradle project
  app/src/main/java/.../model/         Parking model and TCP client
  app/src/main/java/.../modelView/     Connection and parking UI state
  app/src/main/java/.../ui/theme/      Parking and drive screens
arduino-sensor-node/
  parking_sensor_node/                Ethernet sensor sketch
java-server/src/                      Java relay server and entry point
CREDITS.md                            Source history and asset provenance
```

## Running the project

### Requirements

- A JDK with Java 11 support or newer for the standalone server.
- Android Studio with a JDK compatible with Android Gradle Plugin 8.9.1, and Android SDK 35.
- An Android device or emulator running Android 7.0 / API 24 or newer.
- An Arduino board with compatible Ethernet hardware, four photoresistors, and suitable wiring for analog inputs and indicator outputs.
- A local network that allows both devices to reach the server on TCP port `8887`.

### 1. Start the Java server

From the repository root:

```bash
mkdir -p java-server/out
javac --release 11 -d java-server/out java-server/src/*.java
java -cp java-server/out Main
```

The server first waits for the Arduino, then for the phone. Start a fresh server process when repeating the connection sequence.

### 2. Configure and connect the sensor node

Open `arduino-sensor-node/parking_sensor_node/parking_sensor_node.ino` in the Arduino IDE and install the compatible Ethernet library if necessary.

Adjust the sketch's network settings to match your local network:

- `ip`: an available static IP address for the Arduino.
- `server`: the LAN IP address of the computer running the Java server.
- `mac`: a MAC address suitable for your Ethernet device and network.

The sketch uses analog inputs `A0` through `A3` and digital outputs `7`, `6`, `5` and `4`. Check your Ethernet hardware's pin usage before wiring; some shields reserve pin 4 for an SD-card chip select. The occupancy threshold is `lightLevel = 700` and requires calibration for the actual sensors and lighting.

Upload the sketch after starting the server. Confirm the sensor connection before connecting the app.

### 3. Build and connect the Android app

Open `android-client/` in Android Studio, install the required SDK components and sync Gradle. Alternatively, with the JDK and Android SDK configured:

```bash
cd android-client
./gradlew :app:assembleDebug
```

On Windows, use `gradlew.bat :app:assembleDebug`.

Install and launch the app. Enter the Java server's reachable IP address and port `8887`, then select **Connect**. The app's stored default IP is an example from the original setup and must be adjusted for your network.

## Verification

The standalone Java server was compiled with JDK 23 using `--release 11` and `-Xlint:all`, without compiler warnings. A local TCP smoke test passed: eight sensor messages in two four-space batches were acknowledged with `ok` and forwarded unchanged to a simulated phone client.

Android and Arduino builds, device UI behavior and physical sensor behavior have not been verified in this environment. The Android test directories contain starter tests, not coverage of the parking system.

## Current limitations

- Car and gate controls send commands from the app, but the included server does not read or route phone commands. The car firmware is absent.
- The server relies on connection order instead of a role handshake. It has no reconnection flow and does not stop its forwarding loop cleanly when the sensor disconnects.
- TCP traffic is unencrypted and unauthenticated. This prototype is intended for a local development network.
- The app's `connectionTimeOutMs` argument is currently unused; connection timeout behavior is not configured through that parameter.
- Four readings are grouped by message count; the app does not validate that every group contains four distinct spot IDs.

## Project background

Developed collaboratively as a university course project. This portfolio copy preserves the available history from [Allawiq01/smart-parking-system](https://github.com/Allawiq01/smart-parking-system), along with existing source-code author annotations. The available commits were uploaded after the project work and do not represent the full development process or the division of individual contributions.

See [CREDITS.md](CREDITS.md) for attribution and asset notes. No new license is granted by this documentation update.
