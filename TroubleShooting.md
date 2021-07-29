### vesc connect error in control_module (21.7.27.)

```
[ WARN] [1627374900.009947283]: from lane : 0 / from auto : 1
[ WARN] [1627374900.013020260]: lane str : /lane_following/speed / /lane_following/steer
[ WARN] [1627374900.013120611]: twsit str : /twist_cmd / end threshold : 0.500000
[ WARN] [1627374900.042110155]: Control module START ! 
[FATAL] [1627374900.059174327]: Failed to connect to the VESC, SerialException Failed to open the serial port to the VESC. IO Exception (2): No such file or directory, file /tmp/binarydeb/ros-melodic-serial-1.2.1/src/impl/unix.cc, line 151. failed..
[vesc_driver-1] process has finished cleanly
log file: /home/han/.ros/log/02744648-eeb5-11eb-adc7-00044b8d4310/vesc_driver-1*.log
^C[control_module-2] killing on exit
```

If you see above message, you should change `vesc_driver/port` parameter in 
`{$HOME}/rubis_ws/src/control_module/launch/control_module.launch`

with `dmesg` command, you can see VESC's port name in last line (ex : ttyACM0)
Change parameter value to that name and execute below command

```
cd /dev
sudo chmod 777 ${port_name}
```

### Install packages for velodyne lidar(21.7.27)
```
sudo apt-get install ros-melodic-velodyne
sudo apt-get install ros-melodic-velodyne-driver
```

