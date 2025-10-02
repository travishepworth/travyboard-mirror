<h1 align="center">
travyboard
</h1>

## A corne style keyboard with the Pico SDK and TinyUSB

A personal project demonstrating how to build a keyboard using the
Raspberry Pi Pico microcontroller in c++. Intent on expanding to create more powerful
keyboards with more features (wireless coming soon).
All dependencies are included as submodules (save for gcc).

### Photos
<div style="display: grid; grid-template-columns: repeat(2, 1fr); gap: 10px;">
  <img src="./assets/top_view.jpeg" alt="Top view of the device" style="width: 100%; height: auto; display: block;">
  <img src="./assets/bottom.jpeg" alt="Bottom view of the device" style="width: 100%; height: auto; display: block;">
  <img src="./assets/standoffs.jpeg" alt="View of standoffs" style="width: 100%; height: auto; display: block;">
  <img src="./assets/travel_top.jpeg" alt="Top view in travel configuration" style="width: 100%; height: auto; display: block;">
  <img src="./assets/ports.jpeg" alt="Close-up of the ports" style="width: 100%; height: auto; display: block;">
  <img src="./assets/travel.jpeg" alt="Device in travel configuration" style="width: 100%; height: auto; display: block;">
</div>

<details style="margin-top: 20px;">
  <summary>More photos</summary>
    <p>Travel supports standoffs too
  <img src="./assets/travel_with_standoffs.jpeg" alt="Device in travel configuration with standoffs visible" style="max-width: 100%; height: auto; display: block;">
</details>

### Features

- Magnetic 3d printed case: [source](https://cad.onshape.com/documents/85be06b1700996e37f711588/w/e2a6812254d28653ae237cfb/e/5f5ac9c34a74e726287e9f20?renderMode=0&uiState=68ded9fff46771c970db0703)
- Magnetic Travel connector for easy packing
- 3x6 matrix with 3 button thumb clusters and 2 mode keys
- Custom Firmware (wip) - very solid right now but not the most modular
- ws2812 rgb leds on every key
- QMK + VIAL profiles

#### Planned
- Wireless support in v3
- Rotary encoders
- Mode support
- Dynamic layer allocation

### Requirements for building

- Two Raspberry Pi Picos. I have the waveshare zeroes on the actual PCB.
- Cmake and gcc/g++ installed. May want to set up wsl2 on Windows.

### Setup

1. Clone this repository:

```sh
git clone https://github.com/travmonkey/travyboard.git
cd travyboard
```

2. Update the submodules:

```sh
# Includes the pico-sdk and rf modules
git submodule update --init --recursive
```

3. To build the project you need gcc-arm-none-eabi, cmake, and make installed:

```sh
cd firmware
mkdir build && cd build
cmake -DCMAKE_EXPORT_COMPILE_COMMANDS=ON ..
make
```

5. Mount and flash both picos with the master and slave compiled .uf2 code.
```sh
mkdir ~/rpi-pico
sudo fdisk -l # Find the pico device
sudo mount /dev/sdx1 /home/`<user>`/rpi-pico
sudo cp src/devices/right_half/right_half.uf2 /home/`<user>`/rpi-pico/
sudo cp src/devices/left_half/left_half.uf2 /home/`<user>`/rpi-pico/
```

Alternativly you can modify the flashing script include your own directories and username
