# ouster_os1_64

First source
```
cd ouster_os1_64/
source /opt/ros/jazzy/setup.bash
```
Then build and source the package
```
colcon build
source install/setup.bash
```

First LiDAR
```
ros2 launch ouster_ros sensor.launch.xml ouster_ns:=os_a sensor_hostname:=192.168.191.10 upd_dest:=192.168.191.1 lidar_port:=7502 imu_port:=7503 sensor_frame:=os_a_sensor lidar_frmae:=os_a_lidar imu_frame:=os_a_imu point_cloud_frame:=os_a_lidar viz:=true
```

Second LiDAR
```
ros2 launch ouster_ros sensor.launch.xml ouster_ns:=os_b   sensor_hostname:=192.168.190.10 udp_dest:=192.168.190.1   lidar_port:=7504 imu_port:=7505   sensor_frame:=os_b_sensor lidar_frame:=os_b_lidar imu_frame:=os_b_imu point_cloud_frame:=os_b_lidar   viz:=true
```
```
# <name of the connection> can find out by command nmcli con show
# look at the device column. either enp.. or eth

sudo nmcli con add type ethernet ifname <name of the connection> "the name of your liking" \
ipv4.method manual \ 
ipv4.addresses 1.1.1.1/24 \
ipv4.gateway "" \
ipv4.never-default yes \
ipv6.method ignore

sudo nmcli con up "the name of your liking"
```