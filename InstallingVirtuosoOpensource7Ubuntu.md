Notes on installing Virtuoso-Opensource7 on Ubuntu

    `
    git clone git@github.com:openlink/virtuoso-opensource.git Virtuoso-Opensource
    cd Virtuoso-Opensource
    git checkout stable/7
    apt-get install libtool gawk gperf autoconf automake libtool flex bison m4 make openssl libssl-dev
    ./autogen.sh
    ./configure
    make
    `

