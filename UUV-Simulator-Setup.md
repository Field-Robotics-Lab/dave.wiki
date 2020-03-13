Currently DAVE is built upon UUV Simulator.  You will need to install the UUV Simulator from source.  The full, generic directions are [here](https://uuvsimulator.github.io/installation/).  Below is specific directions for compatibility with DAVE.

You will need source for a few of the [UUV Simulator repositories](https://github.com/uuvsimulator).  Here we are using SSH to clone.
```bash
mkdir -p ~/uuv_ws/src
cd ~/uuv_ws/src
git clone git@github.com:uuvsimulator/uuv_simulator.git
git clone git@github.com:uuvsimulator/rexrov2.git
git clone git@github.com:uuvsimulator/uuv_manipulators.git
git clone git@github.com:uuvsimulator/eca_a9.git