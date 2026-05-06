# OCR Service

ROS 2 package for Optical Character Recognition (OCR) on Qualcomm platforms.

Subscribes to an image topic and publishes extracted text as a string topic.

---

## Table of Contents

- [Supported Targets](#supported-targets)
- [APIs](#apis)
- [Usage](#usage)
- [Build from Source](#build-from-source)
- [License](#license)

---

## Supported Targets

| Development Hardware | Qualcomm Dragonwing™ RB3 Gen2 | Qualcomm Dragonwing™ IQ-9075 EVK |
|---|---|---|

---

## APIs

### Client

| Input | Output |
|---|---|
| Topic name: image topic name (String) | Topic name: OCR result (String), OCR request status: Bool |

### Server and Process Node

| Input | Output |
|---|---|
| Topic: `sensor_msgs/Image` | Topic: `std_msgs/String` |

### Test Node

| Input | Output |
|---|---|
| String: image topic name, String: picture path | Topic: `sensor_msgs/Image` |

### Service Message — `ocr_service::ocr_msg::OcrRequest`

```
string image_topic_name
---
string ocr_topic_name
bool success
```

---

## Usage

```bash
# Terminal 1: launch ocr_server
export HOME=/home
source /opt/ros/jazzy/setup.bash
ros2 run ocr_service ocr_server
```

```bash
# Terminal 2: launch ocr_testnode
export HOME=/home
source /opt/ros/jazzy/setup.bash
ros2 run ocr_service ocr_testnode --topic <image_topic> --picture <image_path>
```

```bash
# Terminal 3: launch ocr_client
export HOME=/home
source /opt/ros/jazzy/setup.bash
ros2 run ocr_service ocr_client <image_topic>
```

---

## Build from Source

Source is located at `sources/quic-qrb-ros/ocr_service/` in the workspace.

### Enable the packages

The OCR packages are disabled by default. Remove the disable markers to include them in the build:

```bash
rm sources/quic-qrb-ros/ocr_service/ocr_msg/.disable_package
rm sources/quic-qrb-ros/ocr_service/ocr_ros2node/.disable_package
```

### Build

```bash
cd build-utils/ubuntu/
python3 build.py --gen-debians --package ros-jazzy-ocr-msg
python3 build.py --gen-debians --package ros-jazzy-ocr-service
```

Built `.deb` files are output to:

```
<workspace>/debian_packages/oss/ros-jazzy-ocr-msg/
<workspace>/debian_packages/oss/ros-jazzy-ocr-service/
```

### Build dependencies

| Package | Source |
|---|---|
| `ros-jazzy-example-interfaces` | apt |
| `ros-jazzy-ocr-msg` | built above |
| `python3-opencv` | apt |
| `python-is-python3` | apt |
| `tesseract-ocr` | apt |
| `pytesseract` | pip |

---

## License

This project is licensed under the **BSD 3-Clause-Clear ("New" or "Revised") License**.
