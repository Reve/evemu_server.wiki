**Author:** Jehreg

So, this is my recipe to get evemu-server compiled. Kudos to bloody.rabbit for some code changes and pointers.

1. Install Ubuntu Precise (12.04LTS) with your favorite method.
2. Run the following:
```
apt-get install doxygen
apt-get install libboost-dev
apt-get install libasio-dev
wget https://launchpad.net/ubuntu/+source/cmake/2.8.8-2ubuntu1/+build/3441442/+files/cmake_2.8.8-2ubuntu1_amd64.deb
wget https://launchpad.net/ubuntu/+archive/primary/+files/cmake-data_2.8.8-2ubuntu1_all.deb
apt-get remove cmake-data cmake
dpkg --install cmake-data_2.8.8-2ubuntu1_all.deb cmake_2.8.8-2ubuntu1_amd64.deb 
wget https://launchpad.net/ubuntu/+source/tinyxml/2.5.3-3/+build/1754900/+files/libtinyxml2.5.3_2.5.3-3_amd64.deb
wget https://launchpad.net/ubuntu/+source/tinyxml/2.5.3-3/+build/1754900/+files/libtinyxml-dev_2.5.3-3_amd64.deb
dpkg --install libtinyxml2.5.3_2.5.3-3_amd64.deb libtinyxml-dev_2.5.3-3_amd64.deb
git clone git://github.com/evemuproject/evemu_server.git
mkdir build
cd build
cmake ../evemu_server
make
```