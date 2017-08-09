# Install instruction       
For Debian 8 (linaro 16.09) on Dragon Board 410c   
Note   
Debian 9 is not recommend   
If you want to know details show [here.](https://github.com/Azure/iot-edge/issues/353)   
1. prepare your Db410c   
sudo apt-get update   
sudo apt-get install curl libcurl4-openssl-dev uuid-dev uuid g++ make cmake git unzip libssl-dev libncurses-dev gawk   
sudo apt-get install autoconf automake   
sudo apt-get install libtool   
sudo apt-get install libboost-all-dev   
sudo apt-get install libpthread-stubs0-dev   
2. git clone    
git clone https://github.com/Azure/iot-edge.git   
3. build    
cd iot-edge/tools    
./build.sh    




