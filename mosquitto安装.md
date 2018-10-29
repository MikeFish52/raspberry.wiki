
`wget -c https://github.com/eclipse/mosquitto/archive/v1.4.11.tar.gz`
`tar zxvf v1.4.11.tar.gz`
`cd mosquitto-1.4.11`

`sudo apt install cmake g++ libssl-dev libc-ares-dev uuid-dev xsltproc docbook-xsl`

`mkdir build`
`cd build`

`cmake ..`
`make`
`sudo make install`

