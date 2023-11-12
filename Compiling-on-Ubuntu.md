#### 1. Install the required software

The following command will install Git, CMake, a compiler and the libraries used by The Forgotten Server.

Git will be used to download the source code, and CMake will be used to generate the build files.

Note: **boost-filesystem** is only needed from [4b800b2](https://github.com/otland/forgottenserver/commit/4b800b20558f24344c5024fb3cb9a4974ebad90e)  or older

	$ sudo apt install git cmake build-essential liblua5.4-dev libmysqlclient-dev libboost-system-dev libboost-iostreams-dev libpugixml-dev libcrypto++-dev libfmt-dev sol2 g++-10

Additional package for Ubuntu **20.04**:

	$ sudo apt install libboost-date-time-dev

#### 2. Download the source code

	$ git clone --recursive https://github.com/MillhioreBT/forgottenserver-downgrade.git

#### 3. Generate the build files

	$ cd forgottenserver-downgrade
	$ mkdir build && cd build
	$ cmake ..

#### 4. Build

	$ make