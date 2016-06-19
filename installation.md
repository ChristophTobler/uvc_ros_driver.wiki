# Installation

## Packages
Clone this repository in your catkin workspace.

You will also need to clone [ait_ros_messages](https://github.com/ethz-ait/ait_ros_messages) to republish the images and visualize them (e.g. in rqt_gui).

## MAVLink Submodule

This package depends on MAVLink. To initialize and check out the submodule, run this:

```bash
git submodule init
git submodule update --recursive
```

## Building

Build using `catkin_make` according to the ROS instructions on http://ros.org.

## Set up Permissions

Ubuntu comes with a serial modem manager which interferes heavily with any robotics related use of a serial port (or USB serial). It can deinstalled without side effects:
```bash
sudo apt-get remove modemmanager
```

To get proper permissions for the USB device, run the following script with the device attached:
```bash
sudo usermod -a -G dialout $USER
sudo ./fix_permissions.sh
```
Check the device vendor and product id from the list and enter them when prompted. The printed list has the format
`... {idDevice:idProduct} ...`.

Log out of Ubuntu and Log back in. Unplug the device and plug it back in to load it with the new permissions.
