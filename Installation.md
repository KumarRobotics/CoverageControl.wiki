# Common setup
Workspace directory: `${HOME}/CoverageControl_ws`.  
Add the following lines to your `${HOME}/.bashrc` file and _then_ source `${HOME}/.bashrc` or open a new terminal:
```bash
export COVERAGECONTROL_WS=${HOME}/CoverageControl_ws/
```

Clone the repository:
```bash
mkdir -p ${COVERAGECONTROL_WS}/src
git clone https://github.com/KumarRobotics/CoverageControl.git ${COVERAGECONTROL_WS}/src/CoverageControl
```

We have two options: (1) [Local install](https://github.com/KumarRobotics/CoverageControl/wiki/Installation#local-install), or (2) [Docker](https://github.com/KumarRobotics/CoverageControl/wiki/Installation#docker)

# Local Install
Tested on Ubuntu 22.04 and 20.04.  
[Install latest `cmake`](https://apt.kitware.com/)  

We will need to add the path to `LD_LIBRARY_PATH` in `${HOME}/.bashrc`. Also, we will need to provide an environment variable for `cmake`. Add the following lines to your `.bashrc` file and _then_ source `~/.bashrc` or open a new terminal:   
```bash
export LD_LIBRARY_PATH=${LD_LIBRARY_PATH}:${COVERAGECONTROL_WS}/install/CoverageControl/lib/
export CoverageControlCore_DIR=${COVERAGECONTROL_WS}/install/CoverageControl/
export GeographicLib_DIR=${COVERAGECONTROL_WS}/install/CoverageControl/lib/cmake/GeographicLib/
```

We will store build files in `${COVERAGECONTROL_WS}/build` and install files in `${COVERAGECONTROL_WS}/install/CoverageControl`.  
```bash
cd ${COVERAGECONTROL_WS}/src/CoverageControl
bash install/install_dependencies.sh ${COVERAGECONTROL_WS}/install/CoverageControl  
bash setup.sh -i -d ${COVERAGECONTROL_WS}
```

Try:
```bash
cd ${COVERAGECONTROL_WS}  
./install/CoverageControl/bin/coverage_algorithm
```

We can build **python bindings** by simply adding `-p` flag.  
```bash
bash setup.sh -ip -d ${COVERAGECONTROL_WS}
python src/CoverageControl/python/tests/coverage_algorithm.py
```

### LibTorch extensions

The library provides `libtorch` extensions for using machine learning models within `C++`:
```bash
cd ${COVERAGECONTROL_WS}/src/CoverageControl
bash install/install_libtorch.sh ${HOME}/opt
```
Add the following lines to your `.bashrc` file and _then_ source `~/.bashrc` or open a new terminal: 
```bash
export Torch_DIR=${HOME}/opt/libtorch/
```

We can build libtorch bindings by adding `-t` flag.  
```bash
bash setup.sh -ipt -d ${COVERAGECONTROL_WS}
```

# Docker
Coverage control uses GPU for creating maps. You will need to add Nvidia capability to docker.  
[nvida container toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html)

Download the image and create a container:
```bash
bash ${COVERAGECONTROL_WS}/src/CoverageControl/install/docker/create_gpu_container.sh ${COVERAGECONTROL_WS}
```

This will download the image `gnn` and create a container `gnn-${USER}`.  
The first time, you will be placed in a `bash` terminal. Exit it using `Ctrl + D`.  
Start the container using the following command:
```bash
docker start gnn-$USER
``` 
Execute the following whenever you want to get inside the container terminal:
```bash
docker exec -it gnn-$USER bash
```
Install the library:
```bash
bash src/CoverageControl/setup.sh -ipt
```
If you want `build` directory to persist for development:
```bash
bash src/CoverageControl/setup.sh -iptg ${COVERAGECONTROL_WS}
```

Try:
```bash
python src/CoverageControl/python/tests/coverage_algorithm.py
```


