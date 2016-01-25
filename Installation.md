# Database Installation
All Raspberry Pis that require database interaction require the the installation of the following:
- unixODBC (required by python-pyodbc)
- python-pyodbc
- Polyhedra Lite
- Polyhedra Driver

## Installing unixODBC
1. Run `sudo apt-get install unixodbc unixodbc-dev`

## Installing python-odbc
1. `sudo apt-get install python-pyodbc`

## Installing Polyhedra Lite
1. Download Polyhedra Lite from the [ENEA Website](http://www.enea.com/Embedded-hub/downloads/freeware/Enea-Polyhedra/Enea-Polyhedra-Lite-Linux-RaspberryPi/)

2. Extract the contents of the downloaded file, and move the folder to your home directory. This can be accomplished by running the following, although the file/folder names may be different depending on teh version you are downloading.
    ```
    tar -zxvf lite-linux-raspi-09.00.00.00.tar.gz
    mv -r poly9.0 ~/poly9.0/
    ```
That should extract the download and move the extracted folder to your home directory.

3. Add Polyhedra Lite to your PATH variable:
    ```
    export PATH=~/poly9.0/linux/raspi/bin/:$PATH
    ```

4. Add the above line to `/etc/bash.bashrc` to add the path for each session.
    ```
    ...
    export PATH=~/poly9.0/linux/raspi/bin/:$PATH
    ```

5. You can now access the Polyhedra binaries.

## Installing Polyhedra Driver
1. Download the Polyhedra Driver from the [ENEA Website](https://sites.google.com/site/polyhedradownloadsite/drivers)

2. Extract the download using `tar -zxvf inux-raspi-odbc-09.00.00.00.tar.gz`

3. Move the libpolyod32.so file to the home directory using `mv poly9.0/linux/raspi/bin/libpolyod32.so ~/libpolyod32.so`

4. Modify the ODBC system data sources file by running `nano /etc/odbc.ini` and add the following:

    ```
    [8001]
    Description = Polyhedra connection to 8001
    Driver = polyhedra
    Database = tiberius
    service = 8001
    ```

5. Modify the ODBC drivers file by running `nano /etc/odbcinst.ini` and add the following:
    ```
    [polyhedra]
    Description = Polyhedra ODBC driver
    Driver = /usrl/local/lib/libpolyod32.so
    UsageCount = 1
    ```

6. The polyhedra driver and a data source is now configured correctly.