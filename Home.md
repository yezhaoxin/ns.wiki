sudo cp /etc/apt/sources.list /etc/apt/sources.list.bak
sudo gedit /etc/apt/sources.list
sudo apt-get update && sudo apt-get upgrade
tar -xzvf ns-allinone-2.35.tar.gz
cd /home/yzx/ns-allinone-2.35 
./install
cd ..
 sudo apt-get install build-essential
sudo apt-get install tcl8.4 tcl8.4-dev tk8.4 tk8.4-dev
sudo apt-get install libxmu-dev libxmu-headers
sudo apt-get install tcl8.4 tcl8.4-dev tk8.4 tk8.4-dev
cd /home/yzx/ns-allinone-2.35 
gcc -v
cd..
ls /usr/bin/gcc*
sudo apt-get install gcc-5 gcc-5-multilib g++-5 g++-5-multilib
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-5 40
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-7 50
sudo update-alternatives --config gcc
 sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-5 50
sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-4.9 40
sudo update-alternatives --config g++
ls /usr/bin/gcc*

