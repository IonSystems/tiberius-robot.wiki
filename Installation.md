# Database Installation
All Raspberry Pis that require database interaction require the the installation of the following:
- unixODBC (required by python-pyodbc)
- python-pyodbc



## Instructions

**Instead of steps 1 to 5 you can do this instead: `sudo apt-get install unixodbc unixodbc-dev`**

1. If you haven't already `git clone https://github.com/IonSystems/tiberius-robot.git`
2. `cd` into `tiberius-robot/vendor/unixODBC-2.3.4`
3. `sudo ./configure`
4. `sudo make`
5. `sudo make install`
6. `sudo apt-get install python-pyodbc`
7. Download Polyhedra Lite from [the official website](http://www.enea.com/Embedded-hub/downloads/freeware/Enea-Polyhedra/Enea-Polyhedra-Lite-Linux-RaspberryPi/)
8. Extract the downloaded file and move it to your home directory.(e.g /home/pi/poly9.0)
9. Edit /etc/odbcinst.ini and insert the following:

```
[polyhedra] 
Description = Polyhedra ODBC driver 
Driver = /usr/local/lib/libpolyod32.so 

[polyhedra with logging] 
Description = Polyhedra ODBC driver, with tracing 
Driver = /usr/local/lib/libpolyod32.so 
Trace = yes 
TraceFile = /tmp/polyodbc.log
```

10. Edit etc/odbc.ini and insert the following:

```
[8001] 
Description = Polyhedra connection to 8001 
Driver = polyhedra 
service = 8001 

[8001L] 
Description = Polyhedra connection to 8001 with logging enabled 
Driver = polyhedra with logging 
service = 8001
```

11. Create a new file in your home directory called `odbc.ini`, insert the following:
```
poly86] 
Description = Polyhedra 8.6 
Driver = /home/pat/poly8.6/odbc/libpolyod32.so 
service = 8001
```