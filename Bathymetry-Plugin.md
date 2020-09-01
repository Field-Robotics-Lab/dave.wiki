* The plugin was developed by Micahel Jakuba at WHOI and implemented to the dave project by Woensug Choi.

# Converting grids from NOAA Data
* This process takes much time (approx. 2 hours)

## Install prerequisite packages (approx. 1.5 hours)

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


