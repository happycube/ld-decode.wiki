# Ubuntu 18.04

Note: The required installation environment for ld-decode is Ubuntu 18.04 LTS running on a i5/i7 (or AMD equivalent) with at least 8Gb of RAM.  The files used by the decoder are large so you will also need several terabytes of storage (512Gb is the minimum).

Open a terminal and enter the following commands:


`sudo apt install clang libopencv-dev libfann-dev python3-pip python3-tk`

`pip3 install numpy pandas scipy matplotlib`

Note: As of rev6 the pandas library is no longer required (but is needed if you are installing rev5.1 or previous)

'sudo apt install git qt5-default libqt5charts5 libqt5charts5-dev'

`mkdir ~/github`

`cd ~/github`

`git clone https://github.com/happycube/ld-decode`

`cd ~/github/ld-decode`

`make`

`cd tools/`

`qmake`

`make all`

`sudo make install`



