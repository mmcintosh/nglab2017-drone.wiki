We did not run any of these test at first as the GPS unit was working it was only after it failed that we ran any of these test and we were never able to get the GPS unit to work afterwards -- there were no changes to image or software in between. The data listed below came from the support forums.  


This command should show the GPS if it was working or it did so when it was working.


voxl-inspect-gps

 dt(ms) |fix type|Sats|Latitude(deg)|Longitude(deg)| Alt(m) |Vel(m/s)|HorErr(m)|AltErr(m)|
  200.2 | 3D FIX |  5 |  32.9007509 | -117.2223741 |   10.9 |   0.02 |  33.962 |  30.965 |

This command showed never published.
px4-listener sensor_gps

Command showed gps (INFO) ---> INFO [gps] not running
px4-gps status
px4-qshell gps status

IMU Testing:

voxl-inspect-imu imu_apps

Acc in m/s^2, gyro in rad/s, temp in C

gravity| accl_x accl_y accl_z| gyro_x gyro_y gyro_z|  Temp |
  9.63 |  0.12  -9.57   1.08 |  0.01   0.02   0.00 | 35.03 | 