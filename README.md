# waterlinkedsonar

[![CI](https://github.com/BumblebeeAS/waterlinkedsonar/actions/workflows/ci.yml/badge.svg)](https://github.com/BumblebeeAS/waterlinkedsonar/actions/workflows/ci.yml)
[![Docs](https://github.com/BumblebeeAS/waterlinkedsonar/actions/workflows/docs.yml/badge.svg)](https://bumblebeeas.github.io/waterlinkedsonar/)
[![Release](https://img.shields.io/github/v/release/BumblebeeAS/waterlinkedsonar)](https://github.com/BumblebeeAS/waterlinkedsonar/releases)
[![License](https://img.shields.io/github/license/BumblebeeAS/waterlinkedsonar)](LICENSE)

C++17 client library for the [Water Linked Sonar 3D-15](https://docs.waterlinked.com/sonar-3d/sonar-3d-15-introduction/).

## Features

Supports the Sonar 3D-15 with firmware 1.5.1 or newer.

- **Complete HTTP API:** configures acoustics, imaging range and mode, UDP and IMU output, and time synchronization.
- **Live imaging stream:** receives range images, signal-strength and shaded images, and IMU batches over UDP multicast or unicast.
- **Point clouds:** converts range images into distances and organized or unorganized point clouds, and signal-strength images into linear strength.

## Installation

```bash
sudo apt-get install cmake g++ libcurl4-openssl-dev libsnappy-dev zlib1g-dev \
    nlohmann-json3-dev libprotobuf-dev protobuf-compiler libgtest-dev
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j
ctest --test-dir build
sudo cmake --install build
```

`-DBUILD_TESTING=OFF` and `-DWATERLINKEDSONAR_BUILD_EXAMPLES=OFF` skip the tests and the examples. The package also builds with colcon.

### CMake

To use waterlinkedsonar from a CMake project, find the package and link its imported target:

```cmake
find_package(waterlinkedsonar REQUIRED)
target_link_libraries(your_target PRIVATE waterlinkedsonar::waterlinkedsonar)
```

## Usage

The API reference is at [bumblebeeas.github.io/waterlinkedsonar](https://bumblebeeas.github.io/waterlinkedsonar/).

### Configure the sonar

```cpp
#include <waterlinkedsonar/http/client.hpp>

waterlinked::sonar::SonarClient client("192.168.194.96");
client.set_range({0.5, 10.0});
client.set_acoustics_enabled(true);
```

### Receive data

```cpp
#include <waterlinkedsonar/rip/conversions.hpp>
#include <waterlinkedsonar/udp/receiver.hpp>

using namespace waterlinked::sonar;

Receiver receiver{UdpSocket(UdpSocketConfig{})};
std::vector<float> points;
receiver.on_range_image([&](const RangeImageView& image) {
  range_image_to_points(image, points, PointLayout::UNORGANIZED);
});
receiver.start();
```

Callbacks run on the receiver's thread. The views they receive are valid until the callback returns, so copy any data you keep.

### Examples

Complete programs are in [`examples/`](examples/).

## Attribution

The protocol definition ([`proto/WaterLinkedSonarIntegrationProtocol.proto`](proto/WaterLinkedSonarIntegrationProtocol.proto)) and the test recording ([`test/data/ship_short.sonar`](test/data/ship_short.sonar)) are copied from Water Linked's [wlsonar](https://github.com/waterlinked/wlsonar) under the MIT license in [`proto/LICENSE`](proto/LICENSE) and [`test/data/LICENSE`](test/data/LICENSE).

[`include/waterlinkedsonar/detail/tcb_span.hpp`](include/waterlinkedsonar/detail/tcb_span.hpp) is Tristan Brindle's [span](https://github.com/tcbrindle/span) implementation (Boost Software License 1.0).

## License

MIT. See [LICENSE](LICENSE).
