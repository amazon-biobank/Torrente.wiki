# Instructions to build Torrente in Ubuntu/Debian

## Build dependencies

`sudo apt install build-essential cmake ninja-build pkg-config git zlib1g-dev libssl-dev libgeoip-dev`

`sudo apt install libboost-dev libboost-system-dev libboost-chrono-dev libboost-random-dev`

## Qt Dependencies

Torrente and newer versions of qBittorrent uses Qt 5.14. The available version in default repositories are Qt 5.9. To add a repository reference with Qt 5.14, add this ppa to your repositories:

Bionic (Ubuntu 18):
https://launchpad.net/~beineri/+archive/ubuntu/opt-qt-5.14.0-bionic

`sudo add-apt-repository ppa:beineri/opt-qt-5.14.0-bionic`

Focal (Ubuntu 20):
https://launchpad.net/~beineri/+archive/ubuntu/opt-qt-5.14.0-bionic

`sudo add-apt-repository ppa:beineri/opt-qt-5.14.2-focal`

`sudo apt-get update`

and finally:

`sudo apt install --no-install-recommends qt514base qt514tools qt514svg qt514websockets`

Jammy (Ubuntu 22):

`sudo apt install -y qtbase5-dev qttools5-dev libqt5svg5-dev libqt5websockets5-dev`


## Libtorrent dependency

The libtorrent available in default repositories is 1.2.12, but we need 1.2.13. You can do it in two ways: add it in vcpkg dependencies instructions or build it yourself.

```
git clone https://github.com/arvidn/libtorrent.git
cd libtorrent
git checkout RC_1_2 # or a 1.2.x tag
cmake -B cmake-build-dir/Release -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/usr/local
cmake --build cmake-build-dir/Release
sudo cmake --install cmake-build-dir/Release
```

## VCPKG dependencies

We use vcpkg dependencies, so:

```
git clone https://github.com/amazon-biobank/vcpkg.git
cd ./vcpkg 
./bootstrap-vcpkg.sh
./vcpkg integrate install

./vcpkg install lyra2-file-encryptor
./vcpkg install jsoncpp
./vcpkg install libtorrent (if didn't build it yourself)
```

## Runtime dependency

`sudo apt install python3`

## Build Torrente

```
./ubuntu-build.sh <path_to_your_vcpkg>/installed/x64-linux
cmake --build build
```

## Installing Torrente

`sudo cmake --install build`