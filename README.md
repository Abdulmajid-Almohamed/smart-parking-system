# Smart Parking System

A parking prototype built as a university group project. An Arduino reads sensors at four parking spaces, a Java server passes the readings on, and an Android app shows which spaces are available.

[Watch the project demo](https://youtu.be/16W3iPdV-Gw)

The full course project also included a robot car. This repository contains the parking sensors, server and Android app. The car firmware is not included.

## How it works

```text
Photoresistors -> Arduino + Ethernet -> Java TCP server -> Android app
```

The Arduino reads four photoresistors and compares their values against a light threshold. It updates four indicator outputs and sends each space's status as a line of JSON:

```json
{"id": 1,"isOccupied": true}
```

The server replies with `ok` and forwards the message to the app. The app collects four readings before updating its display. The Arduino repeats this roughly once per second, plus the time spent waiting for replies.

The server uses connection order to tell the devices apart: **connect the Arduino first, then the app**. It accepts one sensor node and one phone.

## Built with

- **Android:** Kotlin, Jetpack Compose, ViewModel, coroutines and Gson
- **Server:** Java and TCP sockets
- **Sensors:** Arduino C++, SPI and the Ethernet library
- **Android build:** Gradle 8.11.1, Android Gradle Plugin 8.9.1 and Kotlin 2.0.21

## Project structure

```text
android-client/                 Android app
arduino-sensor-node/
  parking_sensor_node/          Arduino sketch
java-server/src/                TCP server
```

## Setup

You need a JDK supporting Java 11 for the server, Android Studio with SDK 35 and a compatible JDK, and an Android device or emulator running API 24 or later. The sensor node needs an Arduino with compatible Ethernet hardware, four photoresistors and suitable indicator wiring.

Both devices must be able to reach the server on the local network.

### Start the server

Run these commands from the repository root:

```bash
mkdir -p java-server/out
javac --release 11 -d java-server/out java-server/src/*.java
java -cp java-server/out Main
```

The server listens on port `8887` and waits for the Arduino to connect.

### Connect the Arduino

Open `arduino-sensor-node/parking_sensor_node/parking_sensor_node.ino` in the Arduino IDE. Install the Ethernet library if needed, then update:

- `ip`: an available address for the Arduino on your network
- `server`: the address of the computer running the Java server
- `mac`: the address used by your Ethernet hardware

The sketch reads inputs `A0` to `A3` and uses digital outputs `7`, `6`, `5` and `4`. Check these against the pins used by your Ethernet hardware before wiring. Adjust `lightLevel`, currently `700`, to suit the sensors and lighting.

Upload the sketch and check that the server reports an Arduino connection.

### Run the Android app

Open `android-client/` in Android Studio and sync the Gradle project. To build from a terminal with the SDK and JDK configured:

```bash
cd android-client
./gradlew :app:assembleDebug
```

On Windows, use `gradlew.bat :app:assembleDebug`.

Launch the app, enter the server's IP address and port `8887`, and select **Connect**. Replace the saved IP address with the one for your own setup. Restart the server when repeating the connection sequence.

## Testing

The Java server compiles with JDK 23 using `--release 11` and `-Xlint:all`, with no compiler warnings. A local TCP test sent eight sensor messages in two batches. All eight received an `ok` reply and reached the phone-side test client unchanged.

The Android and Arduino builds still need to be checked. The Android test folders contain the original starter tests; they do not test the parking features.

## What's missing

The app has drive controls and a gate button, but this server does not read or forward their commands. Those controls need additional server code and the missing hardware components to work.

The server also needs better disconnect handling and reconnection support. The app groups readings by message count without checking for duplicate space IDs, and its timeout parameter is unused. TCP connections have no encryption or authentication, so the prototype is intended for a local test network.

## Background

This was a group project at university. The code was originally uploaded to [Allawiq01/smart-parking-system](https://github.com/Allawiq01/smart-parking-system). The existing commits and author comments have been kept. The uploads were made after the project work, so the history does not show the full development process.

See [CREDITS.md](CREDITS.md) for source and image details.
