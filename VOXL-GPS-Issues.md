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

Running services:

 Service Name             |  Enabled  |   Running   |  CPU Usage
-------------------------------------------------------------------
 docker-autorun           | Disabled  | Not Running |
 modallink-relink         | Disabled  | Not Running |
 voxl-auto-logger         | Disabled  | Not Running |
 voxl-camera-server       |  Enabled  |   Running   |    33.2%
 voxl-cpu-monitor         |  Enabled  |   Running   |     0.3%
 voxl-dfs-server          | Disabled  | Not Running |
 voxl-elrs-startup        | Disabled  | Not Running |
 voxl-feature-tracker     | Disabled  | Not Running |
 voxl-flow-server         | Disabled  | Not Running |
 voxl-imu-server          |  Enabled  |   Running   |     2.2%
 voxl-io-server           | Disabled  | Not Running |
 voxl-lepton-server       | Disabled  | Not Running |
 voxl-lepton-tracker      | Disabled  | Not Running |
 voxl-logger              | Disabled  | Not Running |
 voxl-mavcam-manager      |  Enabled  |   Running   |     0.0%
 voxl-mavlink-server      |  Enabled  |   Running   |     0.2%
 voxl-modem               | Disabled  | Not Running |
 voxl-open-vins-server    | Disabled  | Not Running |
 voxl-osd                 | Disabled  | Not Running |
 voxl-portal              |  Enabled  |   Running   |     0.1%
 voxl-px4-imu-server      | Disabled  | Not Running |
 voxl-px4                 | Disabled  | Not Running |
 voxl-qvio-server         |  Enabled  |   Running   |     6.9%
 voxl-rangefinder-server  | Disabled  | Not Running |
 voxl-remote-id           | Disabled  | Not Running |
 voxl-softap              |  Enabled  |  Completed  |
 voxl-state-estimator     | Disabled  | Not Running |
 voxl-static-ip           | Disabled  | Not Running |
 voxl-streamer            |  Enabled  |   Running   |     0.0%
 voxl-tag-detector        | Disabled  | Not Running |
 voxl-tflite-server       | Disabled  | Not Running |
 voxl-time-sync           | Disabled  | Not Running |
 voxl-uvc-server          | Disabled  | Not Running |
 voxl-vision-hub          |  Enabled  |   Running   |     0.9%
 voxl-vrx                 | Disabled  | Not Running |
 voxl-vtx                 | Disabled  | Not Running |
 voxl-wait-for-fs         |  Enabled  |  Completed  |


Errors logged:


-- Logs begin at Thu 2023-03-02 12:58:04 UTC, end at Mon 2025-04-14 21:27:37 UTC. --
Apr 14 21:20:25 m0054 systemd[1]: Starting px4...
Apr 14 21:20:27 m0054 systemd[1]: Started px4.
Apr 14 21:20:27 m0054 voxl-px4[1767]: [INFO] Reading from /etc/modalai/voxl-px4.conf
Apr 14 21:20:27 m0054 voxl-px4[1767]: Found DSP signature file
Apr 14 21:20:27 m0054 voxl-px4[1767]: [INFO] Daemon mode enabled
Apr 14 21:20:27 m0054 voxl-px4[1767]: *************************
Apr 14 21:20:27 m0054 voxl-px4[1767]: AIRFRAME=MULTICOPTER
Apr 14 21:20:27 m0054 voxl-px4[1767]: GPS=NONE
Apr 14 21:20:27 m0054 voxl-px4[1767]: RC=GHST
Apr 14 21:20:27 m0054 voxl-px4[1767]: ESC=VOXL_ESC
Apr 14 21:20:27 m0054 voxl-px4[1767]: POWER MANAGER=VOXLPM
Apr 14 21:20:27 m0054 voxl-px4[1767]: AIRSPEED SENSOR=NONE
Apr 14 21:20:27 m0054 voxl-px4[1767]: DISTANCE SENSOR=NONE
Apr 14 21:20:27 m0054 voxl-px4[1767]: OSD=DISABLE
Apr 14 21:20:27 m0054 voxl-px4[1767]: DAEMON_MODE=ENABLE
Apr 14 21:20:27 m0054 voxl-px4[1767]: SENSOR_CAL=ACTUAL
Apr 14 21:20:27 m0054 voxl-px4[1767]: ARTIFACT_MODE=DISABLE
Apr 14 21:20:27 m0054 voxl-px4[1767]: EXTRA STEPS:
Apr 14 21:20:27 m0054 voxl-px4[1767]:         qshell gps start
Apr 14 21:20:27 m0054 voxl-px4[1767]: *************************
Apr 14 21:20:27 m0054 voxl-px4[1767]: INFO  [px4] mlockall() enabled. PX4's virtual address space is locked into RAM.
Apr 14 21:20:27 m0054 voxl-px4[1767]: INFO  [px4] assuming working directory is rootfs, no symlinks needed.
Apr 14 21:20:27 m0054 voxl-px4[1767]: INFO  [muorb] Got muorb init command
Apr 14 21:20:27 m0054 voxl-px4[1767]: Sending initialization request
Apr 14 21:20:27 m0054 voxl-px4[1767]: Got topic data before configuration complete
Apr 14 21:20:27 m0054 voxl-px4[1767]: Got topic data before configuration complete
Apr 14 21:20:27 m0054 voxl-px4[1767]: Got topic data before configuration complete
Apr 14 21:20:27 m0054 voxl-px4[1767]: *************************
Apr 14 21:20:27 m0054 voxl-px4[1767]: AIRFRAME: MULTICOPTER
Apr 14 21:20:27 m0054 voxl-px4[1767]: GPS: NONE
Apr 14 21:20:27 m0054 voxl-px4[1767]: RC: GHST
Apr 14 21:20:27 m0054 voxl-px4[1767]: ESC: VOXL_ESC
Apr 14 21:20:27 m0054 voxl-px4[1767]: POWER MANAGER: VOXLPM
Apr 14 21:20:27 m0054 voxl-px4[1767]: AIRSPEED SENSOR: NONE
Apr 14 21:20:27 m0054 voxl-px4[1767]: DISTANCE SENSOR: NONE
Apr 14 21:20:27 m0054 voxl-px4[1767]: OSD: DISABLE
Apr 14 21:20:27 m0054 voxl-px4[1767]: ARTIFACT_MODE: DISABLE
Apr 14 21:20:27 m0054 voxl-px4[1767]: EXTRA STEPS:
Apr 14 21:20:27 m0054 voxl-px4[1767]:         qshell gps start
Apr 14 21:20:27 m0054 voxl-px4[1767]: *************************
Apr 14 21:20:27 m0054 voxl-px4[1767]: Running on M0054
Apr 14 21:20:29 m0054 voxl-px4[1767]: INFO  [param] selected parameter default file /data/px4/param/parameters
Apr 14 21:20:30 m0054 voxl-px4[1767]: INFO  [parameters] BSON document size 3215 bytes, decoded 3215 bytes (INT32:49, FLOAT:100)
Apr 14 21:20:30 m0054 voxl-px4[1767]: Starting IMU driver with no rotation
Apr 14 21:20:30 m0054 voxl-px4[1767]: INFO  [qshell] Send cmd: 'icm42688p start -s'
Apr 14 21:20:30 m0054 voxl-px4[1767]: INFO  [qshell] qshell return value timestamp: 13043536, local time: 13046462
Apr 14 21:20:30 m0054 voxl-px4[1767]: INFO  [qshell] Send cmd: 'icp101xx start -I -b 5'
Apr 14 21:20:30 m0054 voxl-px4[1767]: INFO  [qshell] qshell return value timestamp: 13074231, local time: 13077222
Apr 14 21:20:30 m0054 voxl-px4[1767]: Looking for qmc5883l magnetometer
Apr 14 21:20:30 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: muorb aggregator thread running
Apr 14 21:20:30 m0054 voxl-px4[1767]: INFO  [muorb] muorb protobuf initalize method succeeded
Apr 14 21:20:30 m0054 voxl-px4[1767]: INFO  [muorb] succesfully did ADVERTISE_TEST_TYPE
Apr 14 21:20:30 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Creating pthread test_MUORB
Apr 14 21:20:30 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Successfully created px4 task PX4_test_MUORB with tid 2097656
Apr 14 21:20:30 m0054 voxl-px4[1767]: INFO  [muorb] succesfully did SUBSCRIBE_TEST_TYPE
Apr 14 21:20:30 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Creating pthread test_MUORB
Apr 14 21:20:30 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Successfully created px4 task PX4_test_MUORB with tid 2097655
Apr 14 21:20:30 m0054 voxl-px4[1767]: INFO  [muorb] succesfully did TOPIC_TEST_TYPE
Apr 14 21:20:30 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Creating pthread test_MUORB
Apr 14 21:20:30 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Successfully created px4 task PX4_test_MUORB with tid 2097654
Apr 14 21:20:30 m0054 voxl-px4[1767]: INFO  [muorb] succesfully did UNSUBSCRIBE_TEST_TYPE
Apr 14 21:20:30 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Creating pthread test_MUORB
Apr 14 21:20:30 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Successfully created px4 task PX4_test_MUORB with tid 2097653
Apr 14 21:20:30 m0054 voxl-px4[1767]: INFO  [muorb] muorb test passed
Apr 14 21:20:30 m0054 voxl-px4[1767]: ______  __   __    ___
Apr 14 21:20:30 m0054 voxl-px4[1767]: | ___ \ \ \ / /   /   |
Apr 14 21:20:30 m0054 voxl-px4[1767]: | |_/ /  \ V /   / /| |
Apr 14 21:20:30 m0054 voxl-px4[1767]: |  __/   /   \  / /_| |
Apr 14 21:20:30 m0054 voxl-px4[1767]: | |     / /^\ \ \___  |
Apr 14 21:20:30 m0054 voxl-px4[1767]: \_|     \/   \/     |_/
Apr 14 21:20:30 m0054 voxl-px4[1767]: px4 starting.
Apr 14 21:20:30 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Advertising remote topic log_message
Apr 14 21:20:30 m0054 voxl-px4[1767]: INFO  [px4] startup script: /bin/sh /usr/bin/voxl-px4-start 0
Apr 14 21:20:30 m0054 voxl-px4[1767]: INFO  [parameters] Starting param sync THREAD
Apr 14 21:20:30 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Starting param sync THREAD
Apr 14 21:20:30 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: before starting the qshell_entry task
Apr 14 21:20:30 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Creating pthread qshell
Apr 14 21:20:30 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: qshell entry.....
Apr 14 21:20:30 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Successfully created px4 task PX4_qshell with tid 2097652
Apr 14 21:20:30 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Init app map initialized
Apr 14 21:20:30 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: after starting the qshell_entry task
Apr 14 21:20:30 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Marking DeviceNode(parameter_client_reset_request) as advertised in process_remote_topic
Apr 14 21:20:30 m0054 voxl-px4[1767]: INFO  [uORB] Marking DeviceNode(parameter_client_reset_response) as advertised in process_remote_topic
Apr 14 21:20:30 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Advertising remote topic parameter_update
Apr 14 21:20:30 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Marking DeviceNode(parameter_client_set_value_request) as advertised in process_remote_topic
Apr 14 21:20:30 m0054 voxl-px4[1767]: INFO  [uORB] Marking DeviceNode(parameter_server_set_used_request) as advertised in process_remote_topic
Apr 14 21:20:30 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Marking DeviceNode(parameter_server_set_used_response) as advertised in process_remote_topic
Apr 14 21:20:30 m0054 voxl-px4[1767]: INFO  [uORB] Marking DeviceNode(parameter_client_set_value_response) as advertised in process_remote_topic
Apr 14 21:20:30 m0054 voxl-px4[1767]: INFO  [logger] logger started (mode=all)
Apr 14 21:20:30 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Marking DeviceNode(qshell_req) as advertised in process_remote_topic
Apr 14 21:20:30 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: qshell gotten: icm42688p start -s
Apr 14 21:20:30 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:   arg0 = 'icm42688p'
Apr 14 21:20:30 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:   arg1 = 'start'
Apr 14 21:20:30 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:   arg2 = '-s'
Apr 14 21:20:30 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: *** SPI Device ID 0x26000a 2490378
Apr 14 21:20:30 m0054 voxl-px4[1767]: INFO  [uORB] Advertising remote topic sensor_accel
Apr 14 21:20:30 m0054 voxl-px4[1767]: INFO  [uORB] Advertising remote topic sensor_gyro
Apr 14 21:20:30 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: ICM42688P::probe successful!
Apr 14 21:20:30 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: on SPI bus 1
Apr 14 21:20:30 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: icm42688p #0 on SPI bus 1
Apr 14 21:20:30 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:
Apr 14 21:20:30 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: >>> ICM42688P this: b25fff78
Apr 14 21:20:30 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Ok executing command: icm42688p start -s
Apr 14 21:20:30 m0054 voxl-px4[1767]: INFO  [uORB] Advertising remote topic qshell_retval
Apr 14 21:20:30 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: >>> ICM42688P this: b25fff78
Apr 14 21:20:30 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Register interrupt b214ec48 e61f670c b25fff78
Apr 14 21:20:30 m0054 voxl-px4[1767]: INFO  [uORB] Advertising remote topic sensor_gyro_fifo
Apr 14 21:20:30 m0054 voxl-px4[1767]: INFO  [uORB] Advertising remote topic sensor_accel_fifo
Apr 14 21:20:30 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Marking DeviceNode(qshell_req) as advertised in process_remote_topic
Apr 14 21:20:30 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: qshell gotten: icp101xx start -I -b 5
Apr 14 21:20:30 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:   arg0 = 'icp101xx'
Apr 14 21:20:30 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:   arg1 = 'start'
Apr 14 21:20:30 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:   arg2 = '-I'
Apr 14 21:20:30 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:   arg3 = '-b'
Apr 14 21:20:30 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:   arg4 = '5'
Apr 14 21:20:30 m0054 voxl-px4[1767]: INFO  [uORB] Advertising remote topic imu_server
Apr 14 21:20:30 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: *** I2C Device ID 0xb76329 12018473
Apr 14 21:20:30 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Set up I2C bus mutex for bus 5
Apr 14 21:20:30 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: icp101xx #0 on I2C bus 5
Apr 14 21:20:30 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:  address 0x63
Apr 14 21:20:30 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:
Apr 14 21:20:30 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Ok executing command: icp101xx start -I -b 5
Apr 14 21:20:30 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Marking DeviceNode(qshell_req) as advertised in process_remote_topic
Apr 14 21:20:30 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: qshell gotten: qmc5883l sINFO  [qshell] Send cmd: 'qmc5883l start -R 10 -X -b 1'
Apr 14 21:20:30 m0054 voxl-px4[1767]: INFO  [qshell] qshell return value timestamp: 13107431, local time: 13110514
Apr 14 21:20:30 m0054 voxl-px4[1767]: Looking for ist8310 magnetometer
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [qshell] Send cmd: 'ist8310 start -R 10 -X -b 1'
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [qshell] cmd returned with: -1
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [qshell] qshell return value timestamp: 13138062, local time: 13141198
Apr 14 21:20:31 m0054 voxl-px4[1767]: ERROR [qshell] Command failed
Apr 14 21:20:31 m0054 voxl-px4[1767]: Looking for ncp5623c RGB LED
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [qshell] Send cmd: 'rgbled_ncp5623c start -X -b 1 -f 400 -a 56'
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [qshell] cmd returned with: -1
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [qshell] qshell return value timestamp: 13174665, local time: 13177463
Apr 14 21:20:31 m0054 voxl-px4[1767]: ERROR [qshell] Command failed
Apr 14 21:20:31 m0054 voxl-px4[1767]: Starting VOXL ESC driver
Apr 14 21:20:31 m0054 voxl-px4[1767]: tart -R 10 -X -b 1
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:   arg0 = 'qmc5883l'
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:   arg1 = 'start'
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:   arg2 = '-R'
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:   arg3 = '10'
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:   arg4 = '-X'
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:   arg5 = '-b'
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:   arg6 = '1'
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: *** I2C Device ID 0x80d09 527625
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Set up I2C bus mutex for bus 1
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: qmc5883l #0 on I2C bus 1
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:  (external)
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:  address 0xD
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:  rotation 10
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Ok executing command: qmc5883l start -R 10 -X -b 1
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Marking DeviceNode(qshell_req) as advertised in process_remote_topic
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: qshell gotten: ist8310 start -R 10 -X -b 1
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:   arg0 = 'ist8310'
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:   arg1 = 'start'
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:   arg2 = '-R'
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:   arg3 = '10'
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:   arg4 = '-X'
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:   arg5 = '-b'
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:   arg6 = '1'
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: *** I2C Device ID 0x60e09 396809
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Set up I2C bus mutex for bus 1
Apr 14 21:20:31 m0054 voxl-px4[1767]: ERROR [muorb] SLPI: i2c probe failed
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: PX4_qshell: no instance started (no device on bus?)
Apr 14 21:20:31 m0054 voxl-px4[1767]: ERROR [muorb] SLPI: Failed to execute command: ist8310 start -R 10 -X -b 1
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: >>> ICM42688P this: b25fff78
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Marking DeviceNode(qshell_req) as advertised in process_remote_topic
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: qshell gotten: rgbled_ncp5623c start -X -b 1 -f 400 -a 56
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:   arg0 = 'rgbled_ncp5623c'
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:   arg1 = 'start'
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:   arg2 = '-X'
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:   arg3 = '-b'
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:   arg4 = '1'
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:   arg5 = '-f'
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:   arg6 = '400'
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:   arg7 = '-a'
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:   arg8 = '56'
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: *** I2C Device ID 0x7b3809 8075273
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Set up I2C bus mutex for bus 1
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Set i2c address 0x38, fd 3
Apr 14 21:20:31 m0054 voxl-px4[1767]: ERROR [muorb] SLPI: i2c probe failed
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: PX4_qshell: no instance started (no device on bus?)
Apr 14 21:20:31 m0054 voxl-px4[1767]: ERROR [muorb] SLPI: Failed to execute command: rgbled_ncp5623c start -X -b 1 -f 400 -a 56
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [uORB] Advertising remote topic sensor_mag
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Marking DeviceNode(qshell_req) as advertised in process_remote_topic
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: qshell gotten: voxl_esc start
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:   arg0 = 'voxl_esc'
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:   arg1 = 'start'
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [uORB] Advertising remote topic actuator_outputs
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: VOXL_ESC: Starting VOXL ESC driver
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [uORB] Advertising remote topic sensor_baro
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Params: VOXL_ESC_CONFIG: 1
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Params: VOXL_ESC_MODE: 0
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Params: VOXL_ESC_BAUD: 2000000
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Params: VOXL_ESC_FUNC1: 103
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Params: VOXL_ESC_FUNC2: 102
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Params: VOXL_ESC_FUNC3: 104
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Params: VOXL_ESC_FUNC4: 101
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Params: VOXL_ESC_SDIR1: 0
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Params: VOXL_ESC_SDIR2: 0
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Params: VOXL_ESC_SDIR3: 0
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Params: VOXL_ESC_SDIR4: 0
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Params: VOXL_ESC_RPM_MIN: 1000
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Params: VOXL_ESC_RPM_MAX: 7000
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Params: VOXL_ESC_T_PERC: 90
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Params: VOXL_ESC_T_DEAD: 20
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Params: VOXL_ESC_T_EXPO: 35
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Params: VOXL_ESC_T_MINF: 0.150000
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Params: VOXL_ESC_T_COSP: 0.990000
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Params: VOXL_ESC_VLOG: 1
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Params: VOXL_ESC_PUB_BST: 1
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Params: VOXL_ESC_T_WARN: 0
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Params: VOXL_ESC_T_OVER: 0
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Params: GPIO_CTL_CH: 0
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Ok executing command: voxl_esc start
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: VOXL_ESC: Opening UART ESC device 2, baud rate 2000000
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: VOXL_ESC: Successfully opened UART ESC device
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: VOXL_ESC: Detecting ESCs...
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: VOXL_ESC:         ESC ID     : 0
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: VOXL_ESC:         Board Type : 37: ModalAi 4-in-1 ESC (M01INFO  [qshell] Send cmd: 'voxl_esc start'
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [qshell] qshell return value timestamp: 13314875, local time: 13317526
Apr 14 21:20:31 m0054 voxl-px4[1767]: Starting GHST RC driver
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [qshell] Send cmd: 'ghst_rc start -d 7'
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [qshell] qshell return value timestamp: 13349723, local time: 13353820
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [qshell] Send cmd: 'voxlpm start -X -b 2'
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [qshell] qshell return value timestamp: 13388250, local time: 13389756
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [qshell] Send cmd: 'sensors start'
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [qshell] qshell return value timestamp: 13543717, local time: 13546317
Apr 14 21:20:31 m0054 voxl-px4[1767]: 34-1)
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: VOXL_ESC:         Unique ID  : 0x20303033554657150034001C
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: VOXL_ESC:         Firmware   : version   39, hash 9c6233d6
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: VOXL_ESC:         Bootloader : version  183, hash b4fa2cf8
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: VOXL_ESC:         Reply time : 715us
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: VOXL_ESC:
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: VOXL_ESC:         ESC ID     : 1
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: VOXL_ESC:         Board Type : 37: ModalAi 4-in-1 ESC (M0134-1)
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: VOXL_ESC:         Unique ID  : 0x2030303355465715003C001B
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: VOXL_ESC:         Firmware   : version   39, hash 9c6233d6
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: VOXL_ESC:         Bootloader : version  183, hash b4fa2cf8
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: VOXL_ESC:         Reply time : 722us
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: VOXL_ESC:
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: VOXL_ESC:         ESC ID     : 2
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: VOXL_ESC:         Board Type : 37: ModalAi 4-in-1 ESC (M0134-1)
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: VOXL_ESC:         Unique ID  : 0x2030303355465715003F001D
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: VOXL_ESC:         Firmware   : version   39, hash 9c6233d6
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: VOXL_ESC:         Bootloader : version  183, hash b4fa2cf8
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: VOXL_ESC:         Reply time : 718us
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: VOXL_ESC:
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: VOXL_ESC:         ESC ID     : 3
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: VOXL_ESC:         Board Type : 37: ModalAi 4-in-1 ESC (M0134-1)
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: VOXL_ESC:         Unique ID  : 0x20303033554657150034001B
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: VOXL_ESC:         Firmware   : version   39, hash 9c6233d6
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: VOXL_ESC:         Bootloader : version  183, hash b4fa2cf8
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: VOXL_ESC:         Reply time : 730us
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: VOXL_ESC:
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: VOXL_ESC: Use extened rpm packet : 1
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: VOXL_ESC: All ESCs successfully detected
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Marking DeviceNode(qshell_req) as advertised in process_remote_topic
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: qshell gotten: ghst_rc start -d 7
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:   arg0 = 'ghst_rc'
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:   arg1 = 'start'
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:   arg2 = '-d'
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:   arg3 = '7'
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Ok executing command: ghst_rc start -d 7
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [uORB] Advertising remote topic input_rc
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [uORB] Advertising remote topic actuator_outputs_debug
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [uORB] Advertising remote topic esc_status
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Marking DeviceNode(qshell_req) as advertised in process_remote_topic
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: qshell gotten: voxlpm start -X -b 2
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:   arg0 = 'voxlpm'
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:   arg1 = 'start'
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:   arg2 = '-X'
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:   arg3 = '-b'
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:   arg4 = '2'
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: *** I2C Device ID 0xd24411 13779985
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Set up I2C bus mutex for bus 2
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Set i2c address 0x6a, fd 4
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Set i2c address 0x44, fd 4
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [uORB] Advertising remote topic battery_status
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: voxlpm #0 on I2C bus 2
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:  (external)
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:  address 0x44
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Ok executing command: voxlpm start -X -b 2
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [uORB] Advertising remote topic power_monitor
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Marking DeviceNode(qshell_req) as advertised in process_remote_topic
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: qshell gotten: sensors start
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:   arg0 = 'sensors'
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:   arg1 = 'start'
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [uORB] Advertising remote topic sensor_selection
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [uORB] Advertising remote topic sensors_status_imu
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [uORB] Advertising remote topic vehicle_acceleration
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [uORB] Advertising remote topic vehicle_angular_velocity
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [uORB] Advertising remote topic sensor_combined
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [uORB] Advertising remote topic vehicle_air_data
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [uORB] Advertising remote topic vehicle_imu
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [uORB] Advertising remote topic vehicle_imu_status
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Ok executing command: sensors start
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Marking DeviceNode(qshell_req) as advertised in process_remote_topic
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: qshell gotten: ekf2 start
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:   arg0 = 'ekf2'
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:   arg1 = 'start'
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [uORB] Advertising remote topic sensors_status_baro
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [uORB] Advertising remote topic vehicle_attitude
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [uORB] Advertising remote topic vehiclINFO  [qshell] Send cmd: 'ekf2 start'
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [qshell] qshell return value timestamp: 13928414, local time: 13930706
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [qshell] Send cmd: 'mc_pos_control start'
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [qshell] qshell return value timestamp: 14045179, local time: 14047639
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [qshell] Send cmd: 'mc_att_control start'
Apr 14 21:20:31 m0054 voxl-px4[1767]: INFO  [qshell] qshell return value timestamp: 14088297, local time: 14090659
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [qshell] Send cmd: 'mc_rate_control start'
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [qshell] qshell return value timestamp: 14211874, local time: 14214744
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [qshell] Send cmd: 'mc_hover_thrust_estimator start'
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [qshell] qshell return value timestamp: 14259291, local time: 14263649
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [qshell] Send cmd: 'mc_autotune_attitude_control start'
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [qshell] qshell return value timestamp: 14303907, local time: 14306162
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [qshell] Send cmd: 'land_detector start multicopter'
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [qshell] qshell return value timestamp: 14349428, local time: 14352638
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [qshell] Send cmd: 'manual_control start'
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [qshell] qshell return value timestamp: 14402008, local time: 14404799
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [qshell] Send cmd: 'control_allocator start'
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [qshell] qshell return value timestamp: 14771527, local time: 14774002
Apr 14 21:20:32 m0054 voxl-px4[1767]: e_local_position
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [uORB] Advertising remote topic estimator_event_flags
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [uORB] Advertising remote topic estimator_innovation_test_ratios
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [uORB] Advertising remote topic estimator_innovation_variances
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [uORB] Advertising remote topic estimator_innovations
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [uORB] Advertising remote topic estimator_sensor_bias
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [uORB] Advertising remote topic estimator_states
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [uORB] Advertising remote topic estimator_status_flags
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [uORB] Advertising remote topic estimator_status
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Ok executing command: ekf2 start
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [uORB] Advertising remote topic ekf2_timestamps
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [uORB] Advertising remote topic vehicle_odometry
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [uORB] Advertising remote topic estimator_aid_src_baro_hgt
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [uORB] Advertising remote topic estimator_aid_src_fake_pos
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [uORB] Advertising remote topic estimator_aid_src_fake_hgt
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [uORB] Advertising remote topic estimator_aid_src_gravity
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Marking DeviceNode(qshell_req) as advertised in process_remote_topic
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: qshell gotten: mc_pos_control start
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:   arg0 = 'mc_pos_control'
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:   arg1 = 'start'
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [uORB] Advertising remote topic takeoff_status
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Ok executing command: mc_pos_control start
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Marking DeviceNode(qshell_req) as advertised in process_remote_topic
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: qshell gotten: mc_att_control start
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:   arg0 = 'mc_att_control'
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:   arg1 = 'start'
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Ok executing command: mc_att_control start
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Marking DeviceNode(qshell_req) as advertised in process_remote_topic
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: qshell gotten: mc_rate_control start
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:   arg0 = 'mc_rate_control'
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:   arg1 = 'start'
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [uORB] Advertising remote topic rate_ctrl_status
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Ok executing command: mc_rate_control start
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Marking DeviceNode(qshell_req) as advertised in process_remote_topic
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: qshell gotten: mc_hover_thrust_estimator start
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:   arg0 = 'mc_hover_thrust_estimator'
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:   arg1 = 'start'
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Ok executing command: mc_hover_thrust_estimator start
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Marking DeviceNode(qshell_req) as advertised in process_remote_topic
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: qshell gotten: mc_autotune_attitude_control start
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:   arg0 = 'mc_autotune_attitude_control'
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:   arg1 = 'start'
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [uORB] Advertising remote topic autotune_attitude_control_status
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Ok executing command: mc_autotune_attitude_control start
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Marking DeviceNode(qshell_req) as advertised in process_remote_topic
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: qshell gotten: land_detector start multicopter
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:   arg0 = 'land_detector'
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:   arg1 = 'start'
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:   arg2 = 'multicopter'
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Ok executing command: land_detector start multicopter
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [uORB] Advertising remote topic vehicle_land_detected
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Marking DeviceNode(qshell_req) as advertised in process_remote_topic
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: qshell gotten: manual_control start
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:   arg0 = 'manual_control'
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:   arg1 = 'start'
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Ok executing command: manual_control start
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [uORB] Advertising remote topic manual_control_setpoint
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Marking DeviceNode(qshell_req) as advertised in process_remote_topic
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: qshell gotten: control_allocator start
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:   arg0 = 'control_allocator'
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:   arg1 = 'start'
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [uORB] Advertising remote topic control_allocator_status
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [uORB] Marking DeviceNode(control_allocator_status) as advertised in process_remote_topic
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [uORB] Advertising remote topic actuator_motors
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [uORB] Advertising remote topic actuator_servos
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [uORB] Advertising remote topic actuator_servos_trim
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Ok executing command: control_allocator start
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Marking DeviceNode(qshelINFO  [qshell] Send cmd: 'load_mon start'
Apr 14 21:20:32 m0054 voxl-px4[1767]: INFO  [qshell] qshell return value timestamp: 14807696, local time: 14810652
Apr 14 21:20:33 m0054 voxl-px4[1767]: INFO  [qshell] Send cmd: 'rc_update start'
Apr 14 21:20:33 m0054 voxl-px4[1767]: INFO  [qshell] qshell return value timestamp: 15180420, local time: 15182672
Apr 14 21:20:33 m0054 voxl-px4[1767]: INFO  [qshell] Send cmd: 'commander start'
Apr 14 21:20:33 m0054 voxl-px4[1767]: INFO  [qshell] qshell return value timestamp: 15441089, local time: 15442792
Apr 14 21:20:33 m0054 voxl-px4[1767]: INFO  [qshell] Send cmd: 'flight_mode_manager start'
Apr 14 21:20:33 m0054 voxl-px4[1767]: INFO  [qshell] qshell return value timestamp: 15554903, local time: 15557470
Apr 14 21:20:33 m0054 voxl-px4[1767]: INFO  [mavlink] MAVLink only on localhost (set param MAV_{i}_BROADCAST = 1 to enable network)
Apr 14 21:20:33 m0054 voxl-px4[1767]: /usr/bin/voxl-px4-start: line 291: qshell: command not found
Apr 14 21:20:33 m0054 voxl-px4[1767]: l_req) as advertised in process_remote_topic
Apr 14 21:20:33 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: qshell gotten: load_mon start
Apr 14 21:20:33 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:   arg0 = 'load_mon'
Apr 14 21:20:33 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:   arg1 = 'start'
Apr 14 21:20:33 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Ok executing command: load_mon start
Apr 14 21:20:33 m0054 voxl-px4[1767]: INFO  [uORB] Advertising remote topic cpuload
Apr 14 21:20:33 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Marking DeviceNode(qshell_req) as advertised in process_remote_topic
Apr 14 21:20:33 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: qshell gotten: rc_update start
Apr 14 21:20:33 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:   arg0 = 'rc_update'
Apr 14 21:20:33 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:   arg1 = 'start'
Apr 14 21:20:33 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Ok executing command: rc_update start
Apr 14 21:20:33 m0054 voxl-px4[1767]: INFO  [uORB] Advertising remote topic rc_channels
Apr 14 21:20:33 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Marking DeviceNode(qshell_req) as advertised in process_remote_topic
Apr 14 21:20:33 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: qshell gotten: commander start
Apr 14 21:20:33 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:   arg0 = 'commander'
Apr 14 21:20:33 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:   arg1 = 'start'
Apr 14 21:20:33 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Creating pthread commander
Apr 14 21:20:33 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Successfully created px4 task PX4_commander with tid 2097641
Apr 14 21:20:33 m0054 voxl-px4[1767]: INFO  [uORB] Advertising remote topic led_control
Apr 14 21:20:33 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: LED: open /dev/led0 failed (22)
Apr 14 21:20:33 m0054 voxl-px4[1767]: INFO  [uORB] Advertising remote topic tune_control
Apr 14 21:20:33 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Ok executing command: commander start
Apr 14 21:20:33 m0054 voxl-px4[1767]: INFO  [uORB] Advertising remote topic event
Apr 14 21:20:33 m0054 voxl-px4[1767]: INFO  [uORB] Advertising remote topic mavlink_log
Apr 14 21:20:33 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Preflight Fail: Avoidance system not ready
Apr 14 21:20:33 m0054 voxl-px4[1767]: INFO  [uORB] Advertising remote topic health_report
Apr 14 21:20:33 m0054 voxl-px4[1767]: INFO  [uORB] Advertising remote topic failsafe_flags
Apr 14 21:20:33 m0054 voxl-px4[1767]: INFO  [uORB] Advertising remote topic actuator_armed
Apr 14 21:20:33 m0054 voxl-px4[1767]: INFO  [uORB] Advertising remote topic vehicle_control_mode
Apr 14 21:20:33 m0054 voxl-px4[1767]: INFO  [uORB] Advertising remote topic vehicle_status
Apr 14 21:20:33 m0054 voxl-px4[1767]: INFO  [uORB] Advertising remote topic failure_detector_status
Apr 14 21:20:33 m0054 voxl-px4[1767]: INFO  [uORB] Advertising remote topic vehicle_thrust_setpoint
Apr 14 21:20:33 m0054 voxl-px4[1767]: INFO  [uORB] Advertising remote topic vehicle_torque_setpoint
Apr 14 21:20:33 m0054 voxl-px4[1767]: INFO  [uORB] Advertising remote topic vehicle_attitude_setpoint
Apr 14 21:20:33 m0054 voxl-px4[1767]: INFO  [uORB] Advertising remote topic vehicle_rates_setpoint
Apr 14 21:20:33 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Marking DeviceNode(qshell_req) as advertised in process_remote_topic
Apr 14 21:20:33 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: qshell gotten: flight_mode_manager start
Apr 14 21:20:33 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:   arg0 = 'flight_mode_manager'
Apr 14 21:20:33 m0054 voxl-px4[1767]: INFO  [muorb] SLPI:   arg1 = 'start'
Apr 14 21:20:33 m0054 voxl-px4[1767]: INFO  [uORB] Advertising remote topic vehicle_command
Apr 14 21:20:33 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Ok executing command: flight_mode_manager start
Apr 14 21:20:33 m0054 voxl-px4[1767]: INFO  [dataman] data manager file '/data/px4/dataman' size is 7866640 bytes
Apr 14 21:20:33 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Advertising remote topic transponder_report
Apr 14 21:20:33 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Advertising remote topic rtl_time_estimate
Apr 14 21:20:33 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Advertising remote topic position_setpoint_triplet
Apr 14 21:20:33 m0054 voxl-px4[1767]: INFO  [modal_io_bridge] Modal IO Bridge driver starting
Apr 14 21:20:33 m0054 voxl-px4[1767]: INFO  [mavlink] mode: Onboard, data rate: 100000 B/s on udp port 14556 remote port 14557
Apr 14 21:20:33 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Advertising remote topic telemetry_status
Apr 14 21:20:33 m0054 voxl-px4[1767]: INFO  [mavlink] partner IP: 127.0.0.1
Apr 14 21:20:33 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Advertising remote topic vehicle_visual_odometry
Apr 14 21:20:33 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Advertising remote topic offboard_control_mode
Apr 14 21:20:33 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Advertising remote topic obstacle_distance
Apr 14 21:20:33 m0054 voxl-px4[1767]: INFO  [uORB] Advertising remote topic estimator_aid_src_ev_hgt
Apr 14 21:20:33 m0054 voxl-px4[1767]: INFO  [uORB] Advertising remote topic estimator_aid_src_ev_pos
Apr 14 21:20:33 m0054 voxl-px4[1767]: INFO  [uORB] Advertising remote topic estimator_aid_src_ev_vel
Apr 14 21:20:33 m0054 voxl-px4[1767]: INFO  [uORB] Advertising remote topic estimator_aid_src_ev_yaw
Apr 14 21:20:33 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Advertising remote topic timesync_status
Apr 14 21:20:33 m0054 voxl-px4[1767]: INFO  [uORB] Advertising remote topic estimator_baro_bias
Apr 14 21:20:33 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Marking DeviceNode(vehicle_command_ack) as advertised in process_remote_topic
Apr 14 21:20:33 m0054 voxl-px4[1767]: INFO  [mavlink] mode: Normal, data rate: 100000 B/s on udp port 14558 remote port 14559
Apr 14 21:20:33 m0054 voxl-px4[1767]: INFO  [muorb] SLPI: Marking DeviceNode(telemetry_status) as advertised in process_remote_topic
Apr 14 21:20:33 m0054 voxl-px4[1767]: INFO  [uORB] Advertising remote topic actuator_controls_status_0
Apr 14 21:20:33 m0054 voxl-px4[1767]: ERROR [px4] Startup script returned with return value: 32512
Apr 14 21:20:33 m0054 systemd[1]: voxl-px4.service: Main process exited, code=exited, status=255/n/a
Apr 14 21:20:33 m0054 systemd[1]: voxl-px4.service: Failed with result 'exit-code'.
Apr 14 21:20:34 m0054 systemd[1]: voxl-px4.service: Service hold-off time over, scheduling restart.
Apr 14 21:20:34 m0054 systemd[1]: voxl-px4.service: Scheduled restart job, restart counter is at 1.
Apr 14 21:20:34 m0054 systemd[1]: Stopped px4.
Apr 14 21:20:34 m0054 systemd[1]: Starting px4...
Apr 14 21:20:36 m0054 systemd[1]: Started px4.
Apr 14 21:20:36 m0054 voxl-px4[2001]: [INFO] Reading from /etc/modalai/voxl-px4.conf
Apr 14 21:20:36 m0054 voxl-px4[2001]: Found DSP signature file
Apr 14 21:20:36 m0054 voxl-px4[2001]: [INFO] Daemon mode enabled
Apr 14 21:20:36 m0054 voxl-px4[2001]: *************************
Apr 14 21:20:36 m0054 voxl-px4[2001]: AIRFRAME=MULTICOPTER
Apr 14 21:20:36 m0054 voxl-px4[2001]: GPS=NONE
Apr 14 21:20:36 m0054 voxl-px4[2001]: RC=GHST
Apr 14 21:20:36 m0054 voxl-px4[2001]: ESC=VOXL_ESC
Apr 14 21:20:36 m0054 voxl-px4[2001]: POWER MANAGER=VOXLPM
Apr 14 21:20:36 m0054 voxl-px4[2001]: AIRSPEED SENSOR=NONE
Apr 14 21:20:36 m0054 voxl-px4[2001]: DISTANCE SENSOR=NONE
Apr 14 21:20:36 m0054 voxl-px4[2001]: OSD=DISABLE
Apr 14 21:20:36 m0054 voxl-px4[2001]: DAEMON_MODE=ENABLE
Apr 14 21:20:36 m0054 voxl-px4[2001]: SENSOR_CAL=ACTUAL
Apr 14 21:20:36 m0054 voxl-px4[2001]: ARTIFACT_MODE=DISABLE
Apr 14 21:20:36 m0054 voxl-px4[2001]: EXTRA STEPS:
Apr 14 21:20:36 m0054 voxl-px4[2001]:         qshell gps start
Apr 14 21:20:36 m0054 voxl-px4[2001]: *************************
Apr 14 21:20:36 m0054 voxl-px4[2001]: INFO  [px4] mlockall() enabled. PX4's virtual address space is locked into RAM.
Apr 14 21:20:36 m0054 voxl-px4[2001]: INFO  [px4] assuming working directory is rootfs, no symlinks needed.
Apr 14 21:20:36 m0054 voxl-px4[2001]: INFO  [muorb] Got muorb init command
Apr 14 21:20:36 m0054 voxl-px4[2001]: Sending initialization request
Apr 14 21:20:36 m0054 voxl-px4[2001]: *************************
Apr 14 21:20:36 m0054 voxl-px4[2001]: AIRFRAME: MULTICOPTER
Apr 14 21:20:36 m0054 voxl-px4[2001]: GPS: NONE
Apr 14 21:20:36 m0054 voxl-px4[2001]: RC: GHST
Apr 14 21:20:36 m0054 voxl-px4[2001]: ESC: VOXL_ESC
Apr 14 21:20:36 m0054 voxl-px4[2001]: POWER MANAGER: VOXLPM
Apr 14 21:20:36 m0054 voxl-px4[2001]: AIRSPEED SENSOR: NONE
Apr 14 21:20:36 m0054 voxl-px4[2001]: DISTANCE SENSOR: NONE
Apr 14 21:20:36 m0054 voxl-px4[2001]: OSD: DISABLE
Apr 14 21:20:36 m0054 voxl-px4[2001]: ARTIFACT_MODE: DISABLE
Apr 14 21:20:36 m0054 voxl-px4[2001]: EXTRA STEPS:
Apr 14 21:20:36 m0054 voxl-px4[2001]:         qshell gps start
Apr 14 21:20:36 m0054 voxl-px4[2001]: *************************
Apr 14 21:20:36 m0054 voxl-px4[2001]: Running on M0054
Apr 14 21:20:37 m0054 voxl-px4[2001]: INFO  [param] selected parameter default file /data/px4/param/parameters
Apr 14 21:20:38 m0054 voxl-px4[2001]: ERROR [muorb] Couldn't handle topic aggregation in receive callback
Apr 14 21:20:38 m0054 voxl-px4[2001]: INFO  [muorb] muorb protobuf initalize method succeeded
Apr 14 21:20:38 m0054 voxl-px4[2001]: INFO  [muorb] SLPI: Creating pthread test_MUORB
Apr 14 21:20:38 m0054 voxl-px4[2001]: INFO  [muorb] succesfully did ADVERTISE_TEST_TYPE
Apr 14 21:20:38 m0054 voxl-px4[2001]: INFO  [muorb] SLPI: Successfully created px4 task PX4_test_MUORB with tid 2097640
Apr 14 21:20:38 m0054 voxl-px4[2001]: INFO  [muorb] SLPI: Creating pthread test_MUORB
Apr 14 21:20:38 m0054 voxl-px4[2001]: INFO  [muorb] SLPI: Successfully created px4 task PX4_test_MUORB with tid 2097639
Apr 14 21:20:38 m0054 voxl-px4[2001]: INFO  [muorb] succesfully did SUBSCRIBE_TEST_TYPE
Apr 14 21:20:38 m0054 voxl-px4[2001]: INFO  [muorb] succesfully did TOPIC_TEST_TYPE
Apr 14 21:20:38 m0054 voxl-px4[2001]: INFO  [muorb] SLPI: Creating pthread test_MUORB
Apr 14 21:20:38 m0054 voxl-px4[2001]: INFO  [muorb] SLPI: Successfully created px4 task PX4_test_MUORB with tid 2097638
Apr 14 21:20:38 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:20:38 m0054 voxl-px4[2001]: INFO  [muorb] SLPI: Creating pthread test_MUORB
Apr 14 21:20:38 m0054 voxl-px4[2001]: INFO  [muorb] SLPI: Successfully created px4 task PX4_test_MUORB with tid 2097637
Apr 14 21:20:38 m0054 voxl-px4[2001]: INFO  [muorb] succesfully did UNSUBSCRIBE_TEST_TYPE
Apr 14 21:20:38 m0054 voxl-px4[2001]: INFO  [muorb] muorb test passed
Apr 14 21:20:38 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:20:38 m0054 voxl-px4[2001]: ______  __   __    ___
Apr 14 21:20:38 m0054 voxl-px4[2001]: | ___ \ \ \ / /   /   |
Apr 14 21:20:38 m0054 voxl-px4[2001]: | |_/ /  \ V /   / /| |
Apr 14 21:20:38 m0054 voxl-px4[2001]: |  __/   /   \  / /_| |
Apr 14 21:20:38 m0054 voxl-px4[2001]: | |     / /^\ \ \___  |
Apr 14 21:20:38 m0054 voxl-px4[2001]: \_|     \/   \/     |_/
Apr 14 21:20:38 m0054 voxl-px4[2001]: px4 starting.
Apr 14 21:20:38 m0054 voxl-px4[2001]: INFO  [muorb] SLPI: Marking DeviceNode(log_message) as advertised in process_remote_topic
Apr 14 21:20:38 m0054 voxl-px4[2001]: INFO  [px4] startup script: /bin/sh /usr/bin/voxl-px4-start 0
Apr 14 21:20:38 m0054 voxl-px4[2001]: INFO  [parameters] Starting param sync THREAD
Apr 14 21:20:38 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:20:38 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:20:38 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:20:38 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:20:38 m0054 voxl-px4[2001]: INFO  [muorb] SLPI: Preflight Fail: No valid data from Accel 0
Apr 14 21:20:38 m0054 voxl-px4[2001]: INFO  [muorb] SLPI: Preflight Fail: No valid data from Baro 0
Apr 14 21:20:38 m0054 voxl-px4[2001]: INFO  [muorb] SLPI: Preflight Fail: No valid data from Gyro 0
Apr 14 21:20:38 m0054 voxl-px4[2001]: INFO  [muorb] SLPI: Preflight Fail: Avoidance system not ready
Apr 14 21:20:38 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:20:38 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:20:38 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:20:38 m0054 voxl-px4[2001]: INFO  [muorb] SLPI: Marking DeviceNode(parameter_client_reset_request) as advertised in process_remote_topic
Apr 14 21:20:38 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:20:38 m0054 voxl-px4[2001]: INFO  [muorb] SLPI: Marking DeviceNode(parameter_update) as advertised in process_remote_topic
Apr 14 21:20:38 m0054 voxl-px4[2001]: INFO  [muorb] SLPI: Marking DeviceNode(parameter_client_set_value_request) as advertised in process_remote_topic
Apr 14 21:20:38 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:20:38 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:20:39 m0054 voxl-px4[2001]: ERROR [muorb] SERROR [parameters] Timeout waiting for parameter_client_reset_response
Apr 14 21:20:39 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for BAT1_CAPACITY
Apr 14 21:20:39 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for BAT1_N_CELLS
Apr 14 21:20:39 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for BAT1_R_INTERNAL
Apr 14 21:20:39 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for BAT1_V_CHARGED
Apr 14 21:20:39 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for BAT1_V_EMPTY
Apr 14 21:20:39 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for BAT_CRIT_THR
Apr 14 21:20:39 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for CAL_ACC0_ID
Apr 14 21:20:39 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for CAL_ACC0_PRIO
Apr 14 21:20:39 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for CAL_ACC0_XOFF
Apr 14 21:20:39 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for CAL_ACC0_YOFF
Apr 14 21:20:39 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for CAL_ACC0_ZOFF
Apr 14 21:20:39 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for CAL_GYRO0_ID
Apr 14 21:20:39 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for CAL_GYRO0_PRIO
Apr 14 21:20:39 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for CAL_GYRO0_XOFF
Apr 14 21:20:39 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for CAL_GYRO0_YOFF
Apr 14 21:20:39 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for CAL_GYRO0_ZOFF
Apr 14 21:20:39 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for CAL_MAG0_ID
Apr 14 21:20:39 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for CAL_MAG0_PRIO
Apr 14 21:20:39 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for CAL_MAG0_ROT
Apr 14 21:20:39 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for CAL_MAG0_XODIAG
Apr 14 21:20:39 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for CAL_MAG0_XOFF
Apr 14 21:20:39 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for CAL_MAG0_XSCALE
Apr 14 21:20:39 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for CAL_MAG0_YODIAG
Apr 14 21:20:39 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for CAL_MAG0_YOFF
Apr 14 21:20:39 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for CAL_MAG0_YSCALE
Apr 14 21:20:39 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for CAL_MAG0_ZODIAG
Apr 14 21:20:39 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for CAL_MAG0_ZOFF
Apr 14 21:20:39 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for CAL_MAG0_ZSCALE
Apr 14 21:20:39 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for CA_ROTOR0_PX
Apr 14 21:20:39 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for CA_ROTOR0_PY
Apr 14 21:20:39 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for CA_ROTOR1_PX
Apr 14 21:20:39 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for CA_ROTOR1_PY
Apr 14 21:20:39 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for CA_ROTOR2_KM
Apr 14 21:20:39 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for CA_ROTOR2_PX
Apr 14 21:20:39 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for CA_ROTOR2_PY
Apr 14 21:20:39 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for CA_ROTOR3_KM
Apr 14 21:20:39 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for CA_ROTOR3_PX
Apr 14 21:20:39 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for CA_ROTOR3_PY
Apr 14 21:20:39 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for CA_ROTOR_COUNT
Apr 14 21:20:39 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for CBRK_SUPPLY_CHK
Apr 14 21:20:39 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for COM_ARM_SDCARD
Apr 14 21:20:39 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for COM_CPU_MAX
Apr 14 21:20:39 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for COM_DISARM_LAND
Apr 14 21:20:42 m0054 voxl-px4[2001]: ERROR [parameters] TimLPI: VOXL_ESC: Failed to send packet
Apr 14 21:20:42 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:20:42 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:20:42 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:20:42 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:20:42 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:20:42 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:20:42 m0054 voxl-px4[2001]: ERROR [muorb] eout waiting for parameter_client_set_value_response for COM_DISARM_PRFLT
Apr 14 21:20:42 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for COM_FLIGHT_UUID
Apr 14 21:20:42 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for COM_FLTMODE1
Apr 14 21:20:42 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for COM_FLTMODE2
Apr 14 21:20:42 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for COM_FLTMODE3
Apr 14 21:20:42 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for COM_FLTMODE4
Apr 14 21:20:42 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for COM_FLTMODE5
Apr 14 21:20:42 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for COM_FLTMODE6
Apr 14 21:20:42 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for COM_KILL_DISARM
Apr 14 21:20:42 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for COM_OBS_AVOID
Apr 14 21:20:42 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for COM_OF_LOSS_T
Apr 14 21:20:42 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for COM_SPOOLUP_TIME
Apr 14 21:20:42 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for CP_DIST
Apr 14 21:20:42 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for EKF2_EV_QMIN
Apr 14 21:20:42 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for EKF2_GPS_CTRL
Apr 14 21:20:42 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for EKF2_HGT_REF
Apr 14 21:20:42 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for EKF2_IMU_POS_X
Apr 14 21:20:42 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for EKF2_IMU_POS_Y
Apr 14 21:20:42 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for EKF2_IMU_POS_Z
Apr 14 21:20:42 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for EKF2_MAG_DECL
Apr 14 21:20:42 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for EKF2_MAG_TYPE
Apr 14 21:20:42 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for EKF2_REQ_GPS_H
Apr 14 21:20:42 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for EKF2_REQ_SACC
Apr 14 21:20:42 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for EKF2_RNG_CTRL
Apr 14 21:20:42 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for GPS_UBX_DYNMODEL
Apr 14 21:20:42 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for IMU_ACCEL_CUTOFF
Apr 14 21:20:42 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for IMU_DGYRO_CUTOFF
Apr 14 21:20:42 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for IMU_GYRO_DNF_EN
Apr 14 21:20:42 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for IMU_GYRO_RATEMAX
Apr 14 21:20:42 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for LNDMC_ROT_MAX
Apr 14 21:20:42 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for LNDMC_TRIG_TIME
Apr 14 21:20:42 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for LND_FLIGHT_T_LO
Apr 14 21:20:42 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for MAV_TYPE
Apr 14 21:20:42 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for MC_PITCHRATE_D
Apr 14 21:20:42 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for MC_PITCHRATE_I
Apr 14 21:20:42 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for MC_PITCHRATE_MAX
Apr 14 21:20:42 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for MC_PITCHRATE_P
Apr 14 21:20:42 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for MC_PITCH_P
Apr 14 21:20:42 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for MC_ROLLRATE_D
Apr 14 21:20:42 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for MC_ROLLRATE_I
Apr 14 21:20:42 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for MC_ROLLRATE_MAX
Apr 14 21:20:42 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for MC_ROLLRATE_P
Apr 14 21:20:42 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for MC_ROLL_P
Apr 14 21:20:42 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for MC_YAWRATE_I
Apr 14 21:20:44 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for MC_YAWRATE_MAX
Apr 14 21:20:44 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for MC_YAWRATE_P
Apr 14 21:20:44 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for MC_YAW_P
Apr 14 21:20:44 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for MPC_ACC_HOR_MAX
Apr 14 21:20:44 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for MPC_ACC_UP_MAX
Apr 14 21:20:44 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for MPC_HOLD_MAX_XY
Apr 14 21:20:44 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for MPC_HOLD_MAX_Z
Apr 14 21:20:44 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for MPC_JERK_MAX
Apr 14 21:20:44 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for MPC_LAND_SPEED
Apr 14 21:20:44 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for MPC_MANTHR_MIN
Apr 14 21:20:44 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for MPC_THR_HOVER
Apr 14 21:20:44 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for MPC_THR_MAX
Apr 14 21:20:44 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for MPC_TILTMAX_AIR
Apr 14 21:20:44 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for MPC_TKO_RAMP_T
Apr 14 21:20:44 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for MPC_VEL_MANUAL
Apr 14 21:20:44 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for MPC_XY_MAN_EXPO
Apr 14 21:20:44 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for MPC_XY_VEL_D_ACC
Apr 14 21:20:44 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for MPC_XY_VEL_I_ACC
Apr 14 21:20:44 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for MPC_XY_VEL_MAX
Apr 14 21:20:44 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for MPC_XY_VEL_P_ACC
Apr 14 21:20:44 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for MPC_YAW_EXPO
Apr 14 21:20:44 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for MPC_Z_MAN_EXPO
Apr 14 21:20:44 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for MPC_Z_VEL_MAX_UP
Apr 14 21:20:44 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for MPC_Z_VEL_P_ACC
Apr 14 21:20:44 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for NAV_ACC_RAD
Apr 14 21:20:44 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for RC5_MAX
Apr 14 21:20:44 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for RC5_MIN
Apr 14 21:20:44 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for RC5_TRIM
Apr 14 21:20:44 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for RC6_MAX
Apr 14 21:20:44 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for RC6_MIN
Apr 14 21:20:44 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for RC6_TRIM
Apr 14 21:20:44 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for RC7_MAX
Apr 14 21:20:44 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for RC7_MIN
Apr 14 21:20:44 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for RC7_TRIM
Apr 14 21:20:44 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for RC8_MAX
Apr 14 21:20:44 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for RC8_MIN
Apr 14 21:20:44 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for RC8_TRIM
Apr 14 21:20:44 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for RC_CHAN_CNT
Apr 14 21:20:44 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for RC_MAP_FLTMODE
Apr 14 21:20:44 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for RC_MAP_KILL_SW
Apr 14 21:20:44 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for RC_MAP_PITCH
Apr 14 21:20:44 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for RC_MAP_ROLL
Apr 14 21:20:44 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for RC_MAP_THROTTLE
Apr 14 21:20:44 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for RC_MAP_YAW
Apr 14 21:20:45 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for RTL_DESCEND_ALT
Apr 14 21:20:45 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for RTL_RETURN_ALT
Apr 14 21:20:45 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for SDLOG_PROFILE
Apr 14 21:20:45 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for SENS_BOARD_X_OFF
Apr 14 21:20:45 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for SENS_BOARD_Y_OFF
Apr 14 21:20:45 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for SYS_AUTOSTART
Apr 14 21:20:45 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for SYS_HAS_GPS
Apr 14 21:20:45 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for SYS_HAS_MAG
Apr 14 21:20:45 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for THR_MDL_FAC
Apr 14 21:20:45 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for VOXL_ESC_BAUD
Apr 14 21:20:45 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for VOXL_ESC_CONFIG
Apr 14 21:20:45 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for VOXL_ESC_FUNC1
Apr 14 21:20:45 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for VOXL_ESC_FUNC2
Apr 14 21:20:45 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for VOXL_ESC_FUNC3
Apr 14 21:20:45 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for VOXL_ESC_FUNC4
Apr 14 21:20:45 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for VOXL_ESC_RPM_MAX
Apr 14 21:20:45 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for VOXL_ESC_RPM_MIN
Apr 14 21:20:45 m0054 voxl-px4[2001]: ERROR [parameters] Timeout waiting for parameter_client_set_value_response for VOXL_ESC_VLOG
Apr 14 21:20:45 m0054 voxl-px4[2001]: INFO  [parameters] BSON document size 3215 bytes, decoded 3215 bytes (INT32:49, FLOAT:100)
Apr 14 21:20:45 m0054 voxl-px4[2001]: SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:20:45 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:20:45 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:20:45 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:20:45 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:20:45 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:20:45 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:20:45 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:20:45 m0054 voxl-px4[2001]: INFO  [loggerStarting IMU driver with no rotation
Apr 14 21:20:49 m0054 voxl-px4[2001]: ] logger started (mode=all)
Apr 14 21:20:49 m0054 voxl-px4[2001]: INFO  [muorb] SLPI: Marking DeviceNode(qshell_req) as advertised in process_remote_topic
Apr 14 21:20:49 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:20:49 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:20:49 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:20:49 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:20:49 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:20:49 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:20:49 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:20:49 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:20:53 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:20:53 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:20:53 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:20:53 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:20:53 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:20:53 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:20:53 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:20:53 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:20:53 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:04 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:04 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:04 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:21:04 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:04 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:21:04 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:04 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:08 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:08 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:21:08 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:08 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:21:08 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:08 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:08 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:12 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:12 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:21:12 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:12 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:21:12 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:12 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:12 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:21:12 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:12 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:13 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packeINFO  [qshell] Send cmd: 'icm42688p start -s'
Apr 14 21:21:13 m0054 voxl-px4[2001]: ERROR [qshell] command timed out
Apr 14 21:21:13 m0054 voxl-px4[2001]: ERROR [qshell] Command failed
Apr 14 21:21:15 m0054 voxl-px4[2001]: t
Apr 14 21:21:15 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:15 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:21:15 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:15 m0054 voxl-px4[2001]: INFO  [muorb] SLPI: Marking DeviceNode(qshell_req) as advertised in process_remote_topic
Apr 14 21:21:15 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:15 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:15 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:21:15 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:15 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:21:15 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:15 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:19 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:19 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:19 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:21:19 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:19 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:21:19 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:19 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:23 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:23 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:21:23 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:23 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:21:23 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:23 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:27 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:27 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:21:27 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:27 m0054 voxl-px4[2001]: INFO  [muorb] SLPI: Marking DeviceNode(qshell_req) as advertised in process_remote_topic
Apr 14 21:21:27 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:27 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:21:27 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:27 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:27 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:30 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:30 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:21:30 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:30 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:21:30 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:30 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:30 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:21:30 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:30 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:21:30 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:30 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:33 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to INFO  [qshell] Send cmd: 'icp101xx start -I -b 5'
Apr 14 21:21:33 m0054 voxl-px4[2001]: ERROR [qshell] command timed out
Apr 14 21:21:33 m0054 voxl-px4[2001]: ERROR [qshell] Command failed
Apr 14 21:21:33 m0054 voxl-px4[2001]: Looking for qmc5883l magnetometer
Apr 14 21:21:34 m0054 voxl-px4[2001]: send packet
Apr 14 21:21:34 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:34 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:34 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:21:34 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:34 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:21:34 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:34 m0054 voxl-px4[2001]: INFO  [muorb] SLPI: Marking DeviceNode(qshell_req) as advertised in process_remote_topic
Apr 14 21:21:34 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:34 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:38 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:38 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:21:38 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:38 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:38 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:21:38 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:38 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:41 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:41 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:21:41 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:41 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:21:41 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:41 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:41 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:45 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:45 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:21:45 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:45 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:21:45 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:45 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:45 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:21:45 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:45 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:49 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:49 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:21:49 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:49 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:49 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:21:49 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:49 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:21:49 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:49 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:52 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:52 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:52 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:21:52 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:52 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:21:52 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:52 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:53 m0054 voxl-px4[2001]: ERROR [mINFO  [qshell] Send cmd: 'qmc5883l start -R 10 -X -b 1'
Apr 14 21:21:53 m0054 voxl-px4[2001]: ERROR [qshell] command timed out
Apr 14 21:21:53 m0054 voxl-px4[2001]: ERROR [qshell] Command failed
Apr 14 21:21:53 m0054 voxl-px4[2001]: Looking for ist8310 magnetometer
Apr 14 21:21:56 m0054 voxl-px4[2001]: uorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:56 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:56 m0054 voxl-px4[2001]: INFO  [muorb] SLPI: Marking DeviceNode(qshell_req) as advertised in process_remote_topic
Apr 14 21:21:56 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:56 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:21:56 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:56 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:21:56 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:59 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:59 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:21:59 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:59 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:21:59 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:59 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:59 m0054 voxl-px4[2001]: ERROR [gps] invalid device (-d)
Apr 14 21:21:59 m0054 voxl-px4[2001]: ERROR [gps] failed to instantiate object
Apr 14 21:21:59 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:21:59 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:03 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:03 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:22:03 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:03 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:22:03 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:03 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:03 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:22:03 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:03 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:03 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:22:07 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:07 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:07 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:22:07 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:07 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:22:07 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:07 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:11 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:11 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:11 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:22:11 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:11 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:22:11 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:11 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:13 m0054 voxl-px4[2001]: ERROR [INFO  [qshell] Send cmd: 'ist8310 start -R 10 -X -b 1'
Apr 14 21:22:13 m0054 voxl-px4[2001]: ERROR [qshell] command timed out
Apr 14 21:22:13 m0054 voxl-px4[2001]: ERROR [qshell] Command failed
Apr 14 21:22:13 m0054 voxl-px4[2001]: Looking for ncp5623c RGB LED
Apr 14 21:22:14 m0054 voxl-px4[2001]: muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:14 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:14 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:22:14 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:14 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:22:14 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:14 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:14 m0054 voxl-px4[2001]: INFO  [muorb] SLPI: Marking DeviceNode(qshell_req) as advertised in process_remote_topic
Apr 14 21:22:14 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:14 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:18 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:18 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:22:18 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:18 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:22:18 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:18 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:18 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:22:18 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:18 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:22 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:22 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:22:22 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:22 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:22 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:22:22 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:22 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:22:22 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:22 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:25 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:25 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:25 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:22:25 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:25 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:22:25 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:25 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:29 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:29 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:22:29 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:29 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:29 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:22:29 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:29 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:33 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:33 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:22:33 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:33 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:22:33 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:33 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:33 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:33 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESINFO  [qshell] Send cmd: 'rgbled_ncp5623c start -X -b 1 -f 400 -a 56'
Apr 14 21:22:33 m0054 voxl-px4[2001]: ERROR [qshell] command timed out
Apr 14 21:22:33 m0054 voxl-px4[2001]: ERROR [qshell] Command failed
Apr 14 21:22:33 m0054 voxl-px4[2001]: Starting VOXL ESC driver
Apr 14 21:22:36 m0054 voxl-px4[2001]: C: Failed to send packet
Apr 14 21:22:36 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:22:36 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:36 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:22:36 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:36 m0054 voxl-px4[2001]: INFO  [muorb] SLPI: Marking DeviceNode(qshell_req) as advertised in process_remote_topic
Apr 14 21:22:36 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:36 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:36 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:22:36 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:36 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:22:36 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:36 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:40 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:40 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:40 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:22:40 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:40 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:22:40 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:44 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:44 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:22:44 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:44 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:22:44 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:44 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:47 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:47 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:22:47 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:47 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:22:47 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:47 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:47 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:51 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:51 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:22:51 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:51 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:22:51 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:51 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:51 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:22:51 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:51 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:53 m0054 voxl-px4[2001]: EINFO  [qshell] Send cmd: 'voxl_esc start'
Apr 14 21:22:53 m0054 voxl-px4[2001]: ERROR [qshell] command timed out
Apr 14 21:22:53 m0054 voxl-px4[2001]: ERROR [qshell] Command failed
Apr 14 21:22:53 m0054 voxl-px4[2001]: Starting GHST RC driver
Apr 14 21:22:55 m0054 voxl-px4[2001]: RROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:55 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:55 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:22:55 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:55 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:55 m0054 voxl-px4[2001]: INFO  [muorb] SLPI: Marking DeviceNode(qshell_req) as advertised in process_remote_topic
Apr 14 21:22:55 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:55 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:22:55 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:55 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:22:55 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:55 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:58 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:58 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:58 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:22:58 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:58 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:22:58 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:22:58 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:02 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:02 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:23:02 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:02 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:02 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:23:02 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:02 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:06 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:06 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:23:06 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:06 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:23:06 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:06 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:06 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:09 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:23:09 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:09 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:23:09 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:09 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:09 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:23:09 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:09 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:23:09 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:09 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:13 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:13 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:13 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:23:13 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:13 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:23:13 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:13 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:13 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESINFO  [qshell] Send cmd: 'ghst_rc start -d 7'
Apr 14 21:23:13 m0054 voxl-px4[2001]: ERROR [qshell] command timed out
Apr 14 21:23:13 m0054 voxl-px4[2001]: ERROR [qshell] Command failed
Apr 14 21:23:17 m0054 voxl-px4[2001]: C: Failed to send packet
Apr 14 21:23:17 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:17 m0054 voxl-px4[2001]: INFO  [muorb] SLPI: Marking DeviceNode(qshell_req) as advertised in process_remote_topic
Apr 14 21:23:17 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:17 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:23:17 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:17 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:23:17 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:20 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:20 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:23:20 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:20 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:23:20 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:20 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:20 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:24 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:24 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:23:24 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:24 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:23:24 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:24 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:24 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:23:24 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:24 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:28 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:28 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:23:28 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:28 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:28 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:23:28 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:28 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:23:28 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:28 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:31 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:31 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:31 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:23:31 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:31 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:23:31 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:31 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:33 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send pacINFO  [qshell] Send cmd: 'voxlpm start -X -b 2'
Apr 14 21:23:33 m0054 voxl-px4[2001]: ERROR [qshell] command timed out
Apr 14 21:23:33 m0054 voxl-px4[2001]: ERROR [qshell] Command failed
Apr 14 21:23:35 m0054 voxl-px4[2001]: ket
Apr 14 21:23:35 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:35 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:23:35 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:35 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:35 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:23:35 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:35 m0054 voxl-px4[2001]: INFO  [muorb] SLPI: Marking DeviceNode(qshell_req) as advertised in process_remote_topic
Apr 14 21:23:35 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:35 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:39 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:39 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:23:39 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:39 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:23:39 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:39 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:39 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:42 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:42 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:23:42 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:42 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:23:42 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:42 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:42 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:23:42 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:42 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:46 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:46 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:23:46 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:46 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:46 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:23:46 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:46 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:23:46 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:46 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:50 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:50 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:50 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:23:50 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:50 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:23:50 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:50 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:53 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:53 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:23:53 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:53 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:23:53 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:53 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:53 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:53 m0054 voxl-px4[2001]: ERROR [muorb] SLINFO  [qshell] Send cmd: 'sensors start'
Apr 14 21:23:53 m0054 voxl-px4[2001]: ERROR [qshell] command timed out
Apr 14 21:23:53 m0054 voxl-px4[2001]: ERROR [qshell] Command failed
Apr 14 21:23:57 m0054 voxl-px4[2001]: PI: VOXL_ESC: Failed to send packet
Apr 14 21:23:57 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:57 m0054 voxl-px4[2001]: INFO  [muorb] SLPI: Marking DeviceNode(qshell_req) as advertised in process_remote_topic
Apr 14 21:23:57 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:57 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:23:57 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:57 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:23:57 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:57 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:23:57 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:23:57 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:00 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:00 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:24:00 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:00 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:00 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:24:00 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:00 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:24:00 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:00 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:04 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:04 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:04 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:24:04 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:04 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:24:04 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:04 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:08 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:08 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:24:08 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:08 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:08 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:24:08 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:08 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:12 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:12 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:24:12 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:12 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:24:12 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:12 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:12 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:13 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed INFO  [qshell] Send cmd: 'ekf2 start'
Apr 14 21:24:13 m0054 voxl-px4[2001]: ERROR [qshell] command timed out
Apr 14 21:24:13 m0054 voxl-px4[2001]: ERROR [qshell] Command failed
Apr 14 21:24:15 m0054 voxl-px4[2001]: to send packet
Apr 14 21:24:15 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:15 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:24:15 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:15 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:24:15 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:15 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:15 m0054 voxl-px4[2001]: INFO  [muorb] SLPI: Marking DeviceNode(qshell_req) as advertised in process_remote_topic
Apr 14 21:24:15 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:15 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:24:15 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:15 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:19 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:19 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:24:19 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:19 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:19 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:24:19 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:19 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:24:19 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:19 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:23 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:23 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:24:23 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:23 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:24:23 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:23 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:27 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:27 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:24:27 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:27 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:24:27 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:27 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:27 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:30 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:30 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:24:30 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:30 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:24:30 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:30 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:30 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:24:30 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:30 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:34 m0054 voxl-px4[2001]: ERROR [muorINFO  [qshell] Send cmd: 'mc_pos_control start'
Apr 14 21:24:34 m0054 voxl-px4[2001]: ERROR [qshell] command timed out
Apr 14 21:24:34 m0054 voxl-px4[2001]: ERROR [qshell] Command failed
Apr 14 21:24:34 m0054 voxl-px4[2001]: b] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:34 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:34 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:24:34 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:34 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:34 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:24:34 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:34 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:24:34 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:34 m0054 voxl-px4[2001]: INFO  [muorb] SLPI: Marking DeviceNode(qshell_req) as advertised in process_remote_topic
Apr 14 21:24:34 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:34 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:38 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:38 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:38 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:24:38 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:38 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:24:38 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:38 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:41 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:41 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:24:41 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:41 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:41 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:24:41 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:41 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:45 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:45 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:24:45 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:45 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:24:45 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:45 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:45 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:49 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:24:49 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:49 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:24:49 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:49 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:49 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:24:49 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:49 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:24:49 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:49 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:52 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:52 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:52 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:24:52 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:52 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:24:52 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:52 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:54 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed INFO  [qshell] Send cmd: 'mc_att_control start'
Apr 14 21:24:54 m0054 voxl-px4[2001]: ERROR [qshell] command timed out
Apr 14 21:24:54 m0054 voxl-px4[2001]: ERROR [qshell] Command failed
Apr 14 21:24:56 m0054 voxl-px4[2001]: to send packet
Apr 14 21:24:56 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:56 m0054 voxl-px4[2001]: INFO  [muorb] SLPI: Marking DeviceNode(qshell_req) as advertised in process_remote_topic
Apr 14 21:24:56 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:56 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:24:56 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:56 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:24:56 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:24:56 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:00 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:00 m0054 voxl-px4[2001]: INFO  [muorb] SLPI: Marking DeviceNode(qshell_req) as advertised in process_remote_topic
Apr 14 21:25:00 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:00 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:25:00 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:00 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:25:00 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:00 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:00 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:03 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:03 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:25:03 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:03 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:25:03 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:03 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:03 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:25:03 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:03 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:07 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:07 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:25:07 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:07 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:07 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:25:07 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:07 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:25:07 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:07 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:11 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:11 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:11 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:25:11 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:11 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:25:11 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:11 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:14 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VINFO  [qshell] Send cmd: 'mc_rate_control start'
Apr 14 21:25:14 m0054 voxl-px4[2001]: ERROR [qshell] command timed out
Apr 14 21:25:14 m0054 voxl-px4[2001]: ERROR [qshell] Command failed
Apr 14 21:25:14 m0054 voxl-px4[2001]: OXL_ESC: Failed to send packet
Apr 14 21:25:14 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:14 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:25:14 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:14 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:14 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:25:14 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:14 m0054 voxl-px4[2001]: INFO  [muorb] SLPI: Marking DeviceNode(qshell_req) as advertised in process_remote_topic
Apr 14 21:25:14 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:14 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:18 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:18 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:25:18 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:18 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:25:18 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:18 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:18 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:21 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:21 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:25:21 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:21 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:25:21 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:21 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:21 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:25:21 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:21 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:25:25 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:25 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:25 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:25:25 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:25 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:25:25 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:25 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:29 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:29 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:25:29 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:29 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:25:29 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:29 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:33 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:33 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:25:33 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:33 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:25:33 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:33 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:33 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:34 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to sINFO  [qshell] Send cmd: 'mc_hover_thrust_estimator start'
Apr 14 21:25:34 m0054 voxl-px4[2001]: ERROR [qshell] command timed out
Apr 14 21:25:34 m0054 voxl-px4[2001]: ERROR [qshell] Command failed
Apr 14 21:25:36 m0054 voxl-px4[2001]: end packet
Apr 14 21:25:36 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:36 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:25:36 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:36 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:25:36 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:36 m0054 voxl-px4[2001]: INFO  [muorb] SLPI: Marking DeviceNode(qshell_req) as advertised in process_remote_topic
Apr 14 21:25:36 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:36 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:36 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:25:36 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:36 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:40 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:40 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:25:40 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:40 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:40 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:25:40 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:40 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:25:40 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:40 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:43 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:43 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:43 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:25:43 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:43 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:25:43 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:43 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:47 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:47 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:25:47 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:47 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:47 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:25:47 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:47 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:51 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:51 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:25:51 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:51 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:25:51 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:51 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:51 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:54 m0054 voxl-px4[2001]: ERROR [muoINFO  [qshell] Send cmd: 'mc_autotune_attitude_control start'
Apr 14 21:25:54 m0054 voxl-px4[2001]: ERROR [qshell] command timed out
Apr 14 21:25:54 m0054 voxl-px4[2001]: ERROR [qshell] Command failed
Apr 14 21:25:54 m0054 voxl-px4[2001]: rb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:54 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:54 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:25:54 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:54 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:25:54 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:54 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:54 m0054 voxl-px4[2001]: INFO  [muorb] SLPI: Marking DeviceNode(qshell_req) as advertised in process_remote_topic
Apr 14 21:25:54 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:54 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:25:54 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:54 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:58 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:58 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:25:58 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:58 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:58 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:25:58 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:58 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:25:58 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:25:58 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:01 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:01 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:01 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:26:01 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:01 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:26:01 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:01 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:05 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:05 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:26:05 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:05 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:05 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:26:05 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:05 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:09 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:09 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:26:09 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:09 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:26:09 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:09 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:09 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:26:09 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:13 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:13 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:26:13 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:13 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:13 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:26:13 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:13 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:26:13 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:13 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:14 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to sINFO  [qshell] Send cmd: 'land_detector start multicopter'
Apr 14 21:26:14 m0054 voxl-px4[2001]: ERROR [qshell] command timed out
Apr 14 21:26:14 m0054 voxl-px4[2001]: ERROR [qshell] Command failed
Apr 14 21:26:16 m0054 voxl-px4[2001]: end packet
Apr 14 21:26:16 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:16 m0054 voxl-px4[2001]: INFO  [muorb] SLPI: Marking DeviceNode(qshell_req) as advertised in process_remote_topic
Apr 14 21:26:16 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:16 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:16 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:26:16 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:16 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:26:16 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:16 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:20 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:20 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:26:20 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:20 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:20 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:26:20 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:20 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:24 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:24 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:26:24 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:24 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:26:24 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:24 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:27 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:27 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:26:27 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:27 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:26:27 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:27 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:27 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:26:27 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:27 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:31 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:31 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:26:31 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:31 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:31 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:26:31 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:31 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:26:31 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:31 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:34 m0054 voxl-px4[2001]: ERROR [muoINFO  [qshell] Send cmd: 'manual_control start'
Apr 14 21:26:34 m0054 voxl-px4[2001]: ERROR [qshell] command timed out
Apr 14 21:26:34 m0054 voxl-px4[2001]: ERROR [qshell] Command failed
Apr 14 21:26:35 m0054 voxl-px4[2001]: rb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:35 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:35 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:35 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:26:35 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:35 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:26:35 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:35 m0054 voxl-px4[2001]: INFO  [muorb] SLPI: Marking DeviceNode(qshell_req) as advertised in process_remote_topic
Apr 14 21:26:35 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:35 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:38 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:38 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:26:38 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:38 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:38 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:26:38 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:38 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:42 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:42 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:26:42 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:42 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:26:42 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:42 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:42 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:26:42 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:46 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:46 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:26:46 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:46 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:46 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:26:46 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:46 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:26:49 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:49 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:49 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:26:49 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:49 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:26:49 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:49 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:53 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:53 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:26:53 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:53 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:53 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:26:53 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:53 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:54 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: INFO  [qshell] Send cmd: 'control_allocator start'
Apr 14 21:26:54 m0054 voxl-px4[2001]: ERROR [qshell] command timed out
Apr 14 21:26:54 m0054 voxl-px4[2001]: ERROR [qshell] Command failed
Apr 14 21:26:57 m0054 voxl-px4[2001]: Failed to send packet
Apr 14 21:26:57 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:57 m0054 voxl-px4[2001]: INFO  [muorb] SLPI: Marking DeviceNode(qshell_req) as advertised in process_remote_topic
Apr 14 21:26:57 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:57 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:26:57 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:57 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:26:57 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:26:57 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:27:00 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:27:00 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:27:00 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:27:00 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:27:00 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:27:00 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:27:00 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:27:00 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:27:00 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:27:04 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:27:04 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:27:04 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:27:04 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:27:04 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:27:04 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:27:04 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:27:04 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:27:04 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:27:08 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:27:08 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:27:08 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:27:08 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:27:08 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:27:08 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:27:08 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:27:11 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:27:11 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:27:11 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:27:11 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:27:11 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:27:11 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:27:14 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packetINFO  [qshell] Send cmd: 'load_mon start'
Apr 14 21:27:14 m0054 voxl-px4[2001]: ERROR [qshell] command timed out
Apr 14 21:27:14 m0054 voxl-px4[2001]: ERROR [qshell] Command failed
Apr 14 21:27:15 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:27:15 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:27:15 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:27:15 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:27:15 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:27:15 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:27:15 m0054 voxl-px4[2001]: INFO  [muorb] SLPI: Marking DeviceNode(qshell_req) as advertised in process_remote_topic
Apr 14 21:27:15 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:27:15 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:27:19 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:27:19 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:27:19 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:27:19 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:27:19 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:27:19 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:27:19 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:27:19 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:27:23 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:27:23 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:27:23 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:27:23 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:27:23 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:27:23 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:27:23 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:27:26 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:27:26 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:27:26 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:27:26 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:27:26 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:27:26 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:27:26 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:27:30 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:27:30 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:27:30 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:27:30 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:27:30 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:27:30 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:27:30 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:27:34 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:27:34 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:27:34 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:27:34 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:27:34 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:27:34 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:27:34 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:27:34 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:27:34 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXLINFO  [qshell] Send cmd: 'rc_update start'
Apr 14 21:27:34 m0054 voxl-px4[2001]: ERROR [qshell] command timed out
Apr 14 21:27:34 m0054 voxl-px4[2001]: ERROR [qshell] Command failed
Apr 14 21:27:37 m0054 voxl-px4[2001]: _ESC: Failed to send packet
Apr 14 21:27:37 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:27:37 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:27:37 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:27:37 m0054 voxl-px4[2001]: INFO  [muorb] SLPI: Marking DeviceNode(qshell_req) as advertised in process_remote_topic
Apr 14 21:27:37 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:27:37 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:27:37 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: BARO #0 failed:  TIMEOUT!
Apr 14 21:27:37 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet
Apr 14 21:27:37 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: Accel #0 fail:  TIMEOUT!
Apr 14 21:27:37 m0054 voxl-px4[2001]: ERROR [muorb] SLPI: VOXL_ESC: Failed to send packet