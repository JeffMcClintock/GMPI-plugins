# GMPI-plugins
Example plugins which use the GMPI Audio Plugin SDK

## Getting Started

To clone and create the project, open a command prompt and proceed as follows:

```sh
git clone https://github.com/JeffMcClintock/GMPI-plugins
cd GMPI-Plugins
mkdir build
cd build
cmake ..
cmake --build .
```

## Using your modules on macOS and Linux

A module built only on Windows works in SynthEdit on Windows, but SynthEdit's export log marks it "Windows only" and the macOS plugin is exported without it. To export for every platform, the module must be built for each one and installed as a universal bundle. [Porting modules to macOS and Linux](https://synthedit.com/guides/porting-modules/) on the SynthEdit site explains how; `plugins/Gain_with_resource_xml` here is the example it refers to.

## Linux

### Building

You need GCC 13 or newer, CMake 3.30 or newer (Ubuntu 24.04's packaged CMake is 3.28; `sudo snap install cmake --classic` gets a current one) and these packages:

```sh
sudo apt-get install ninja-build g++ pkg-config \
  libwayland-dev wayland-protocols libxkbcommon-dev libdecor-0-dev \
  libx11-dev libxext-dev libdbus-1-dev \
  libfreetype-dev libfontconfig1-dev libharfbuzz-dev libpng-dev \
  libpipewire-0.3-dev libasound2-dev
```

Then:

```sh
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build
```

The plugins are written to `build/plugins/<name>/`.

### Installing

Copy each plugin to the folder its format is scanned from, then restart (or rescan in) your host:

| Format | File | Install to |
|---|---|---|
| GMPI | `<name>.gmpi` (and `<name>.gmpi.xml`, where there is one) | `~/.local/share/SynthEdit/modules` |
| VST3 | the whole `<name>_VST3.vst3` folder | `~/.vst3` |
| CLAP | `<name>_CLAP.clap` | `~/.clap` |

For example:

```sh
mkdir -p ~/.local/share/SynthEdit/modules ~/.vst3 ~/.clap
cp build/plugins/SawDemo/SawDemo.gmpi ~/.local/share/SynthEdit/modules/
cp -r build/plugins/SawDemo/SawDemo_VST3.vst3 ~/.vst3/
cp build/plugins/SawDemo/SawDemo_CLAP.clap ~/.clap/
```

Or configure with `-DSE_LOCAL_BUILD=ON` and every build copies the plugins to those folders for you.

Prebuilt plugins are attached to each [CI run](https://github.com/JeffMcClintock/GMPI-plugins/actions) as the `Linux_Plugins` artifact; they install the same way.

The standalone examples (`SawDemo_STANDALONE`, `GainGui_STANDALONE`) need no installing: run them from the build folder. They need a Wayland session and PipeWire.
