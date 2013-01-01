**Author:** Jehreg

So, this is my recipe to get evemu-server compiled. Kudos to bloody.rabbit for some code changes and pointers.

1. Install Ubuntu Precise (12.04LTS) with your favorite method.
2. Run the following:
```
wget https://launchpad.net/ubuntu/+source/cmake/2.8.8-2ubuntu1/+build/3441442/+files/cmake_2.8.8-2ubuntu1_amd64.deb
wget https://launchpad.net/ubuntu/+archive/primary/+files/cmake-data_2.8.8-2ubuntu1_all.deb
apt-get remove cmake-data cmake
dpkg --install cmake-data_2.8.8-2ubuntu1_all.deb cmake_2.8.8-2ubuntu1_amd64.deb 
git clone git://github.com/evemuproject/evemu_server.git
mkdir build
cd build
cmake ../evemu_server
make
```

If you use x86 architecture, use ```https://launchpad.net/ubuntu/+source/cmake/2.8.8-2ubuntu1/+build/3441445/+files/cmake-dbg_2.8.8-2ubuntu1_i386.deb``` to download cmake binaries instead of amd64 one