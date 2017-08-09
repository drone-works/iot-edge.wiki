# Install instruction
<BR>
For Debian 8 (linaro 16.09) on Dragon Board 410c <br/>
Note <br/>
Debian 9 is not recommend <BR>  
If you want to know details show[here](https://github.com/Azure/iot-edge/issues/353) 
[Here](https://github.com/Azure/iot-edge/issues/353)
<BR> 
1. prepare your Db410c <BR>
sudo apt-get update  <BR>
sudo apt-get install curl libcurl4-openssl-dev uuid-dev uuid g++ make cmake git unzip libssl-dev libncurses-dev gawk<BR>
sudo apt-get install autoconf automake<BR>
sudo apt-get install libtool<BR>
sudo apt-get install libboost-all-dev<BR>
sudo apt-get install libpthread-stubs0-dev<BR>
2. git clone <BR>
git clone https://github.com/Azure/iot-edge.git <BR> 
3. build <BR>
cd iot-edge/tools 
./build.sh 




