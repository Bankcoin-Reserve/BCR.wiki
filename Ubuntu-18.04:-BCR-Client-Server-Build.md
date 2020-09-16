
```
# Ubuntu 18.04 - e2-medium GCP w/SSD 30GB


sudo apt-get install build-essential libtool bsdmainutils autotools-dev autoconf pkg-config automake python3
sudo apt-get install libssl-dev libgmp-dev libevent-dev libboost-all-dev libsodium-dev cargo
sudo apt-get install software-properties-common
sudo add-apt-repository ppa:pivx/pivx
sudo apt-get update
sudo apt-get install libdb4.8-dev libdb4.8++-dev
sudo apt-get install libminiupnpc-dev

sudo apt-get install libzmq3-dev

sudo apt-get install libqt5gui5 libqt5core5a libqt5dbus5 libqt5svg5-dev libqt5charts5-dev qttools5-dev qttools5-dev-tools libprotobuf-dev protobuf-compiler libqrencode-dev


# Berkeley DB
./contrib/install_db4.sh `pwd`


# ./configure BDB_LIBS="-L${BDB_PREFIX}/lib -ldb_cxx-4.8" BDB_CFLAGS="-I${BDB_PREFIX}/include" 

./configure --enable-hardening --enable-cxx --disable-shared --with-pic BDB_LIBS="-L${BDB_PREFIX}/lib -ldb_cxx-4.8" BDB_CFLAGS="-I${BDB_PREFIX}/include"  --with-zmq --with-qrencode

# Prepare the OSX SDK in the gitian builder inputs directory
mkdir -p ~/pivx/contrib/gitian-builder/inputs
cp MacOSX10.11.sdk.tar.gz ~/pivx/contrib/gitian-builder/inputs

export BDB_PREFIX='/home/adgeese_lbc/pivx/db4'
export NAME=satoshi
export VERSION=4.2.0
nohup ./gitian-build.py --docker -j 4 -m 13000 -b $NAME $VERSION &



```
