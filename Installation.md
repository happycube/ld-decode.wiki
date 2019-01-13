# Ubuntu 18.04

Note: The required installation environment for ld-deocde is Ubuntu 18.04 LTS.

Open a terminal and enter the following commands:


`sudo apt install clang libopencv-dev libfann-dev python3-pip python3-tk`

`pip3 install numpy pandas scipy matplotlib`

`mkdir ~/github`

`cd ~/github`

`git clone https://github.com/happycube/ld-decode`

`cd ~/github/ld-decode`

`make`

`cd tools/`

`sudo apt install libqt5charts5 libqt5charts5-dev`

`qmake`

`make all`

`sudo make install`



