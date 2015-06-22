# Welcome to the RestfulProtobuf wiki!

# Install Protobuf
To install the bleeding edge of Google Protocol Buffer, follow these steps (Ubuntu):

* Install prerequisites by typing
```
sudo apt-get install curl build-essential autoconf libtool git
```
* Clone Github project into your local workspace
```
git clone https://github.com/google/protobuf.git
cd protobuf/
```
* Compile and install protobuf (this may take a long time):
```
./autogen.sh
./configure
make
make check
sudo make install
sudo ldconfig
```
* Finally check if everything went okay:
```
protoc --version
```
This should return something like `libprotoc 3.0.0`