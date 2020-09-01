* The plugin was developed by Micahel Jakuba at WHOI and implemented to the dave project by Woensug Choi.

# Converting grids from NOAA Data
* This process takes much time (approx. 2 hours)

## Install prerequisite packages (approx. 1.5 hours)

### download bathymetry source file
```bash
cd bathy_dave_plugin/mkbathy
wget -O bathymetry_source.tar.bz2 https://www.dropbox.com/s/x3acdnnpw3ej9b4/bathymetry_source.tar.bz2?dl=1
tar xvfj bathymetry_source.tar.bz2
cd ..
```

### unzip dependency files (meshlab portable)
from dave project folder
```bash
cd bathy_dave_plugin/mkbathy/mkbathy_dependencies
tar xvfj meshlab_linux_portable.tar.bz2
cd ../../
```

### Packages for bash script

```bash
sudo apt-get install gmt gmt-dcw gmt-gshhg apcalc sqlite3 checkinstall libudunits2-dev libgdal-dev libgeos-dev libproj-dev
```

### Install gdal and pdal

- Install proj version ≥ 6.0

     - Download latest proj release at '[https://github.com/OSGeo/PROJ/releases](https://github.com/OSGeo/PROJ/releases)'

     - unzip and install from downloaded latest source file (here, flag -j4 means using 4 cores)

```bash
tar -xzf proj-$VERSION.tar.gz && cd proj-$VERSION
./configure && make -j4
sudo checkinstall -y -install
proj --version
```

- Install gdal

     - Download latest proj release at '[https://github.com/OSGeo/gdal/releases](https://github.com/OSGeo/gdal/releases)'

     - unzip and install from downloaded latest source file (here, flag -j4 means using 4 cores)

     * do install padal (down below) while 'make -j4' running to save some time

```bash
tar -xzf gdal-$VERSION.tar.gz && cd gdal-$VERSION
./configure --enable-shared --with-python=python3 --with-proj=/usr/local
make -j4
sudo checkinstall -y -install
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/lib
echo "export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/lib" >> ~/.bashrc
gdalinfo --version
```

- Install pdal

     - Download latest proj release at '[https://github.com/PDAL/PDAL/releases](https://github.com/PDAL/PDAL/releases)'

     - unzip and install from downloaded latest source file (here, flag -j4 means using 4 cores)

     * if stopped at log file opned with vi type ':q' to quit

```bash
tar -xzf PDAL-$VERSION-src.tar.gz && cd PDAL-$VERSION-src
cmake . && sudo checkinstall -y -install
pdal --version
```

## Run mkbathy.sh script to convert data (approx. 0.5 hours)

```bash
cd mkbathy
chmod +x mkbthy.sh
./mkbathy.sh
```
converted gazebo model files will be saved at bathy_dave_plugin/bathymetry



# Run test

## Video tutorial

[Video tutorial link (2 min 50 sec)](https://www.youtube.com/watch?v=jxifYkoMM3w)

[![Video tutorial link (2 min 50 sec)](https://img.youtube.com/vi/jxifYkoMM3w/0.jpg)](https://www.youtube.com/watch?v=jxifYkoMM3w)

## How-to
0. Close all running gazebo
```bash
pkill gzserver
```
1. Run gazebo with roslaunch command for bathy_dave launch file
```bash
roslaunch bathy_dave_plugin bathy_dave.launch
```
2. Run pased gazebo by clicking play button at the bottom-left of the window
3. Wait until initial bathymetry is loaded based on the initial rexrov spawned position
4. Zoom out to see the edge of the loaded bathymetry grid tile and the rexrov
5. Give ocean current to move rexrov toward the edge of the grid tile
* Run this command on new terminal
```bash
rosservice call /hydrodynamics/set_current_velocity "velocity: 5.0 
horizontal_angle: 2.8 
vertical_angle: 0.0" 
```
