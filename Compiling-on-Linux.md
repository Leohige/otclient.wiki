# Ubuntu

#### 1. Download/install the required software

To compile on Ubuntu, you will need to download and install:
* [Git](https://git-scm.com/download/linux)
* [GCC 11+](https://gcc.gnu.org/install/download.html)
* [Python 3.6](https://www.python.org/downloads/)
* [CMake](https://cmake.org/download/)

Execute the following in _Terminal_:
```
sudo apt-get update
sudo apt-get install -y git cmake build-essential libglew-dev libx11-dev python3 python3-pip python3-setuptools
```

#### 2. Set up Conan

Execute the following in _Terminal_:
```
pip install wheel
pip install conan
```

Restart _Terminal_

#### 3. Download the source code
Execute the following in Terminal:
```
git clone --recursive https://github.com/leohige/otclient.git
```

#### 4. Install depencencies

Execute the following in _Terminal_ inside otclient folder:
```
mkdir build
cd build
conan install .. -s build_type=Release --build=missing
```

#### 5. Build
Execute the following in _Terminal_ inside build folder:
```
cmake .. -DCMAKE_BUILD_TYPE=Release
cmake --build . --config Release
```
#### 6. Moving
The compiled file is located at ```otclient/build/src/bin```

Execute the following in _Terminal_ inside build folder:
```
cd src/bin
mv otclient ../../../
```