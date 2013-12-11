Notes on installing Virtuoso-Opensource7 on Ubuntu


    git clone git@github.com:openlink/virtuoso-opensource.git Virtuoso-Opensource
    cd Virtuoso-Opensource
    git checkout stable/7
    apt-get install libtool gawk gperf autoconf automake libtool flex bison m4 make openssl libssl-dev
    ./autogen.sh
    ./configure
    make
    sudo checkinstall make install


Now virtuoso is installed.
Next is setting up a user and starting virtuoso:

    useradd virtuoso --home /usr/local/virtuoso-opensource
    chown -R virtuoso /usr/local/virtuoso-opensource
    cd /usr/local/virtuoso-opensource/var/lib/virtuoso/db
    sudo -H -u virtuoso ../../../../bin/virtuoso-t -f &

Now Virtuoso should be running.
Next is setting up virtuoso for use by LSM:
* Go to `http://localhost:8890/conductor/`
* Log in using dba / dba
* Go to `System Admin -> User Accounts` and edit user `dba`
* Change the password (2x) and click `Save`
* edit user `SPARQL`
* Add the role `SPARQL_UPDATE` and click `Save`
* Go to `Linked Data` and execute the query:
    CREATE GRAPH <http://lsm.deri.ie/OpenIoT/sensormeta#>
    CREATE GRAPH <http://lsm.deri.ie/OpenIoT/sensordata#>
    CREATE GRAPH <http://lsm.deri.ie/OpenIoT/functionaldata#>


