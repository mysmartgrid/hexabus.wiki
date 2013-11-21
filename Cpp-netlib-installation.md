# Installation

Unfortunately, cpp-netlib does not provide an automatic installation mechanism. I used the following procedure: Download from [github](https://github.com/cpp-netlib/cpp-netlib/downloads). Unzip, then

    $ mkdir build
    $ cd build
    $ cmake -DCMAKE_BUILD_TYPE=Release ..
    $ make
    $ sudo cp -r libs/src/*.a /usr/local/lib
    $ cd ..
    $ sudo cp -r boost /usr/local/include

## Links & notes

* http://stackoverflow.com/questions/15055298/how-to-link-against-cpp-netlib