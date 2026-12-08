
# Building VDA5050 Core from Source on macOS

This guide describes how to build and run the VDA5050 Core C++
library natively on macOS.

> [!NOTE]
> These instructions have been validated on Apple Silicon (arm64)
> with macOS 26.5.2. ROS 2 support and Python bindings are not
> covered by this guide.

## Prerequisites

- macOS
- C++17 compatible compiler
- Xcode Command Line Tools
- Homebrew
- Git
- CMake 3.8 or higher

Install the Xcode Command Line Tools if they are not already
installed:

```bash
xcode-select --install
```

Install [Homebrew](https://brew.sh/) if it is not already available.

## Install Dependencies

Install the required dependencies using Homebrew:

```bash
brew install cmake \
    pkg-config \
    fmt \
    nlohmann-json \
    openssl@3 \
    googletest \
    mosquitto
```

The following dependencies are used:

| Dependency | Purpose |
| --- | --- |
| CMake | Build configuration and compilation |
| pkg-config | Library dependency discovery |
| fmt | String formatting and logging |
| nlohmann-json | JSON serialization and deserialization |
| OpenSSL | SSL/TLS support for MQTT |
| GoogleTest | Unit and integration testing |
| Mosquitto | Local MQTT broker |
| Paho MQTT C/C++ | MQTT client communication |

Paho MQTT C and C++ will be built from source in the following
section.

## Create a Workspace

Create a workspace for the source code, dependencies and build
files:

```bash
mkdir -p ~/vda5050_ws/src
mkdir -p ~/vda5050_ws/dependencies
```

Clone the VDA5050 Core repository:

```bash
cd ~/vda5050_ws/src

git clone https://github.com/ros-industrial/vda5050_core.git
```

## Build Paho MQTT from Source

VDA5050 Core requires the Paho MQTT C++ library, which also
depends on the Paho MQTT C library.

The required Paho MQTT libraries could not be obtained through
the Homebrew installation route used during validation. The
following procedure builds both libraries from source.

### Clone Paho MQTT C++

```bash
cd ~/vda5050_ws/dependencies

git clone --branch v1.6.0 --recurse-submodules \
    https://github.com/eclipse-paho/paho.mqtt.cpp.git

cd paho.mqtt.cpp
```

The `--recurse-submodules` option retrieves the bundled Paho MQTT C
dependency.

### Configure the Build

```bash
cmake -S . -B build-macos \
    -DCMAKE_BUILD_TYPE=Release \
    -DPAHO_WITH_MQTT_C=ON \
    -DPAHO_WITH_SSL=ON \
    -DPAHO_BUILD_SHARED=ON \
    -DPAHO_BUILD_STATIC=OFF \
    -DPAHO_BUILD_SAMPLES=OFF \
    -DPAHO_BUILD_EXAMPLES=OFF \
    -DPAHO_BUILD_TESTS=OFF \
    -DOPENSSL_ROOT_DIR="$(brew --prefix openssl@3)" \
    -DCMAKE_INSTALL_PREFIX="$HOME/vda5050_ws/dependencies/install"
```

### Build and Install

```bash
cmake --build build-macos --parallel 4

cmake --install build-macos
```

The Paho MQTT libraries will be installed locally under:

```text
~/vda5050_ws/dependencies/install
```

Installing the libraries into the workspace avoids modifying
system-wide library installations and allows CMake to locate
the required dependencies through `CMAKE_PREFIX_PATH`.

## Build VDA5050 Core

Navigate to the VDA5050 Core repository:

```bash
cd ~/vda5050_ws/src/vda5050_core
```

Configure the standalone C++ build:

```bash
cmake -S ./vda5050_core \
    -B "$HOME/vda5050_ws/build-macos" \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_PREFIX_PATH="$HOME/vda5050_ws/dependencies/install;$(brew --prefix)" \
    -DOPENSSL_ROOT_DIR="$(brew --prefix openssl@3)" \
    -DENABLE_ROS2=OFF \
    -DBUILD_PYTHON=OFF \
    -DBUILD_EXAMPLES=ON \
    -DBUILD_TESTING=ON
```

### Build Options

| Option | Value | Effect |
| --- | --- | --- |
| `ENABLE_ROS2` | `OFF` | Disables ROS 2 message support |
| `BUILD_PYTHON` | `OFF` | Disables Python bindings |
| `BUILD_EXAMPLES` | `ON` | Builds the C++ examples |
| `BUILD_TESTING` | `ON` | Builds the available tests |

Compile the library:

```bash
cmake --build "$HOME/vda5050_ws/build-macos" --parallel 4
```

The compiled libraries and executables can be found in the
`build-macos` directory.

## Testing

Some integration tests require an active MQTT broker listening
on `localhost:1883`.

### Start the MQTT Broker

Open a terminal and start Mosquitto:

```bash
mosquitto -v -p 1883
```

Keep the broker running throughout testing.

If Mosquitto is already running, the existing broker can be
reused.

### Run the Tests

Open another terminal and navigate to the build directory:

```bash
cd ~/vda5050_ws/build-macos
```

List the available tests:

```bash
ctest -N
```

Run the unit and integration tests:

```bash
ctest --output-on-failure
```

During validation on Apple Silicon macOS, all 14 tests in the
standalone build passed.

The number of available tests may change as the library develops.

## Run the Examples

The existing C++ examples can be executed directly without
ROS 2 or Docker.

Ensure that the MQTT broker is running before starting the
examples.

### Master Example

Open a terminal and run:

```bash
cd ~/vda5050_ws/build-macos/examples

./master_example
```

The master is responsible for assigning orders and monitoring
the state of the AGV.

### Client Adapter Example

Open another terminal and run:

```bash
cd ~/vda5050_ws/build-macos/examples

./adapter_example
```

The client adapter receives orders from the master, simulates
navigation and reports execution results through MQTT.

The master and client adapter communicate through the local
MQTT broker.

### Monitor MQTT Messages

Optionally, open another terminal to monitor the VDA5050
messages exchanged between the master and client adapter:

```bash
mosquitto_sub -h localhost -p 1883 -t 'uagv/#' -v
```

This allows inspection of connection, order, state and instant
action messages.

Use `Ctrl+C` to stop the master and client adapter when testing
is complete.

## Troubleshooting

### Paho MQTT C++ Not Found

If CMake reports that `PahoMqttCpp` cannot be found, ensure that
the Paho MQTT libraries have been successfully built and
installed.

Verify that the dependency installation directory is included
in `CMAKE_PREFIX_PATH` when configuring VDA5050 Core:

```bash
-DCMAKE_PREFIX_PATH="$HOME/vda5050_ws/dependencies/install;$(brew --prefix)"
```

Reconfigure the build after correcting the dependency path.

### OpenSSL Not Found

If CMake cannot locate OpenSSL, ensure that OpenSSL is installed:

```bash
brew install openssl@3
```

Specify the OpenSSL installation path when configuring the build:

```bash
-DOPENSSL_ROOT_DIR="$(brew --prefix openssl@3)"
```

### MQTT Connection Failure

If MQTT-related tests or examples fail to connect, check whether
Mosquitto is listening on port 1883:

```bash
lsof -nP -iTCP:1883 -sTCP:LISTEN
```

If no MQTT broker is running, start Mosquitto:

```bash
mosquitto -v -p 1883
```

Navigate to the build directory and rerun the failed tests:

```bash
cd ~/vda5050_ws/build-macos

ctest --rerun-failed --output-on-failure
```

### Address Already in Use

If Mosquitto reports the following error:

```text
Error: Address already in use
```

Check whether another MQTT broker is already listening on
port 1883:

```bash
lsof -nP -iTCP:1883 -sTCP:LISTEN
```

If Mosquitto is already running, reuse the existing broker
instead of starting another instance.

## Known Limitations

- This procedure has been validated on Apple Silicon macOS.
- Intel-based macOS systems have not been validated using this
  procedure.
- ROS 2 support and Python bindings are disabled in this build.

For general usage and integration instructions, refer to the
[README](../README.md).
