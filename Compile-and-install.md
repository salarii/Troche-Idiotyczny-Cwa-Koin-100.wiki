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
make install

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
Qt4 and protobuf:         
apt-get install libqt4-dev libprotobuf-dev protobuf-compiler

Optional:     
sudo apt-get install libminiupnpc-dev (must add --with-miniupnpc option with configure)    
sudo apt-get install libqrencode-dev

!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
example for centos:

yum install  autoconf

yum install automake 

./autogen.sh 

and  than I tried such configuration:

/configure  --enable-debug  --with-gui=qt4

now I have to fill what is missing, this  machine was fresh so:

yum install gcc-c++

I knew  in advance:

yum install PackageKit-qt-devel.i686

ok now I tried to be smart:

yum -y groupinstall "Development Tools"

yum -y install wget

yum update -y && reboot

wget http://download.oracle.com/berkeley-db/db-4.8.30.NC.tar.gz

tar -xzvf db-4.8.30.NC.tar.gz

cd ./db-4.8.30.NC.tar.gz

cd build_unix

../dist/configure --prefix=/usr    --enable-compat185  --enable-dbm --disable-static --enable-cxx

make 

make install

yum install boost boost-devel boost-doc

yum install openssl openssl-devel

download: http://pocoproject.org/releases/poco-1.4.6/poco-1.4.6p4.tar.gz

tar xvfz poco-1.4.6p4.tar.gz

cd poco-1.4.6p4

./configure --no-tests --no-samples --omit=CppUnit,XML    
make    
make install

wget http://protobuf.googlecode.com/files/protobuf-2.5.0.tar.bz2

tar xfj protobuf-2.5.0.tar.bz2

cd protobuf-2.5.0

./configure

make

make install

protobuff  remains  missing  so : 

./configure  --enable-debug  --with-gui=qt4  PKG_CONFIG_PATH=/usr/local/lib/pkgconfig

make 

!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!

Ubuntu  14.04  example

apt-get install automake

apt-get install autoconf

apt-get install g++

apt-get install build-essential 

apt-get install pkg-config

apt-get install qtbase5-dev

apt-get install qttools5-dev-tools

apt-get install libssl-dev

apt-get install libboost1.54-all-dev

apt-get install wget

wget http://download.oracle.com/berkeley-db/db-4.8.30.NC.tar.gz

tar -xzvf db-4.8.30.NC.tar.gz

cd ./db-4.8.30.NC

cd build_unix

../dist/configure --prefix=/usr    --enable-compat185  --enable-dbm --disable-static --enable-cxx

make

make install

cd ../..

apt-get install libpoco-dev

wget http://protobuf.googlecode.com/files/protobuf-2.5.0.tar.bz2

tar xfj protobuf-2.5.0.tar.bz2

cd protobuf-2.5.0

./configure

make

make install

cd ..

apt-get install  git 

git clone https://github.com/salivan-ratcoin-dev-team/dims

cd  dims

./autogen.sh 

./configure  --enable-debug  --with-gui=qt5 // no  problem  with protobuff  this  time 

make






