# Microsoft Visual Studio 2022 with Conan

#### 1. Download/install the required software

To compile on Windows, you will need to download and install:
* [Git](https://git-scm.com/download/win)
* [Visual Studio 2022 Community](https://www.visualstudio.com/vs/)
* [Python 3.6+](https://www.python.org/downloads/)

#### 2. Set up Conan and CMake

Execute the following in _Terminal_ or _Powershell_:
```
pip install conan
pip install cmake
```

Restart _Terminal_ or _Powershell_

#### 3. Download the source code

    git clone --recursive https://github.com/leohige/otclient.git

#### 4. Install depencencies

Execute the following in _Terminal_ or _Powershell_ inside otclient folder:
```
mkdir build
cd build
conan install .. -s build_type=Release --build=missing
```

#### 5. Build
Execute the following in _Terminal_ or _Powershell_ inside build folder:
```
cmake .. -DCMAKE_BUILD_TYPE=Release
cmake --build . --config Release
```
#### 6. Moving
The compiled file is located at ```otclient/build/src/bin```

Execute the following in _Terminal_ or _Powershell_ inside build folder:
```
cd src/bin
mv otclient.exe ../../../
```