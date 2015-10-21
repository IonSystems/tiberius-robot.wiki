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

