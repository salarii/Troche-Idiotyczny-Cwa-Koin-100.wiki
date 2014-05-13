Linux

essentials:
sudo apt-get install build-essential libtool autotools-dev(if needed) autoconf
(automake sometimes)

ssl:
sudo apt-get install libssl-dev

boost:
sudo apt-get install libboost-all-dev

Berkeley DB:
need 4.8 version for wallet
http://download.oracle.com/berkeley-db/db-4.8.30.NC.tar.gz
tar xvfz db-4.8.30.NC.tar.gz
cd db-4.8.30.NC/build_unix
../dist/configure --enable-cxx --prefix=/usr/local
make

POCO library:
download: http://pocoproject.org/releases/poco-1.4.6/poco-1.4.6p4.tar.gz
tar xvfz  poco-1.4.6p4.tar.gz
cd poco-1.4.6p4.tar.gz
./configure --no-tests --no-samples --omit=CppUnit,XML
make -s -j8
make -s install

pkg ??
sudo apt-get pkg-config

For GUI..
Qt4 and protobuf
apt-get install libqt4-dev libprotobuf-dev protobuf-compiler

Optional:
sudo apt-get install libminiupnpc-dev (must add --with-miniupnpc option with configure)
sudo apt-get install libqrencode-dev

sudo apt-get install libminiupnpc-dev (must add --with-miniupnpc option with configure)
sudo apt-get install libqrencode-dev


asdasdasd
asdasdasdasdasdasdasdasd
asdasdasdasdasdasdasdasdasdasd



