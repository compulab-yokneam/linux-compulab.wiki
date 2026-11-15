# Kernel Build Manual

## Prerequisites
It is up to developers to prepare the host machine; it requires:

* [Setup Cross Compiler](https://github.com/compulab-yokneam/linux-compulab/wiki/Cross-Compiler)
* Install these packages:
```
sudo apt-get update
sudo apt-get install --yes build-essential
```

## CompuLab Linux Kernel setup

* WorkDir:
```
mkdir -p compulab-kernel && cd compulab-kernel
```

* Set a CompuLab machine:

| Machine | Command Line |
|---|---|
|mcm-imx8m-plus|export MACHINE=compulab_v8
|mcm-imx8pv2|export MACHINE=compulab_v8
|ucm-imx8m-plus|export MACHINE=compulab_v8
|som-imx8m-plus|export MACHINE=compulab_v8
|iot-gate-imx8plus|export MACHINE=compulab_v8
|iotdin-imx8p|export MACHINE=compulab_v8
|iot-gate-imx8pv2|export MACHINE=compulab_v8

* Clone the source code:
```
target_branch=linux-compulab_v6.18.20
git clone -b ${target_branch} https://github.com/compulab-yokneam/linux-compulab.git
cd linux-compulab
```

## Compile the Kernel

* Apply the default CompuLab config:
```
make O=build ${MACHINE}_defconfig
```

* Ussue menuconfig on order to change the default CompuLab configuration:
```
make O=build menuconfig
```

* Build the kernel, modules and device tree files:
```
nice make O=build -j`nproc`
```

* Build the device tree files only:
```
nice make O=build -j`nproc` dtbs
```
## Create linux-image deb packages
* Issue ``bindeb-pkg``
```
nice make O=build -j`nproc` bindeb-pkg
```
* Install procedure<br>
Copy the created packages to the device and issue:
```
dpkg -i /path/to/deb/folder/*.deb
```