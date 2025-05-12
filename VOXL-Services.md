

voxl-inspect-services


 Service Name             |  Enabled  |   Running   |  CPU Usage
-------------------------------------------------------------------
 docker-autorun           | Disabled  | Not Running |  
 modallink-relink         | Disabled  | Not Running |  
 voxl-auto-logger         | Disabled  | Not Running |  
 voxl-camera-server       |  Enabled  |   Running   |    32.0%
 voxl-cpu-monitor         |  Enabled  |   Running   |     0.3%
 voxl-dfs-server          | Disabled  | Not Running |  
 voxl-elrs-startup        | Disabled  | Not Running |  
 voxl-feature-tracker     | Disabled  | Not Running |  
 voxl-flow-server         | Disabled  | Not Running |  
 voxl-imu-server          |  Enabled  |   Running   |     2.0%
 voxl-io-server           | Disabled  | Not Running |  
 voxl-lepton-server       | Disabled  | Not Running |  
 voxl-lepton-tracker      | Disabled  | Not Running |  
 voxl-logger              | Disabled  | Not Running |  
 voxl-mavcam-manager      |  Enabled  |   Running   |     0.0%
 voxl-mavlink-server      |  Enabled  |   Running   |     2.4%
 voxl-modem               | Disabled  | Not Running |  
 voxl-open-vins-server    | Disabled  | Not Running |  
 voxl-osd                 | Disabled  | Not Running |  
 voxl-portal              |  Enabled  |   Running   |     0.1%
 voxl-px4-imu-server      | Disabled  | Not Running |  
 voxl-px4                 |  Enabled  |   Running   |    15.7%
 voxl-qvio-server         |  Enabled  |   Running   |    14.5%
 voxl-rangefinder-server  | Disabled  | Not Running |  
 voxl-remote-id           | Disabled  | Not Running |  
 voxl-softap              | Disabled  | Not Running |  
 voxl-state-estimator     | Disabled  | Not Running |  
 voxl-static-ip           | Disabled  | Not Running |  
 voxl-streamer            |  Enabled  |   Running   |     0.0%
 voxl-tag-detector        | Disabled  | Not Running |  
 voxl-tflite-server       | Disabled  | Not Running |  
 voxl-time-sync           | Disabled  | Not Running |  
 voxl-uvc-server          | Disabled  | Not Running |  
 voxl-vision-hub          |  Enabled  |   Running   |     1.3%
 voxl-vrx                 | Disabled  | Not Running |  
 voxl-vtx                 | Disabled  | Not Running |  
 voxl-wait-for-fs         |  Enabled  |  Completed  |  


Same table with versions

 Service Name             |  Version  |  Enabled  |   Running   |  CPU Usage
-------------------------------------------------------------------------------
 docker-autorun           |    1.3.1  | Disabled  | Not Running |  
 modallink-relink         |    1.1.3  | Disabled  | Not Running |  
 voxl-auto-logger         |    0.4.9  | Disabled  | Not Running |  
 voxl-camera-server       |    2.0.8  |  Enabled  |   Running   |    32.0%
 voxl-cpu-monitor         |    0.5.1  |  Enabled  |   Running   |     0.3%
 voxl-dfs-server          |    0.2.0  | Disabled  | Not Running |  
 voxl-elrs-startup        |    0.3.4  | Disabled  | Not Running |  
 voxl-feature-tracker     |    0.5.2  | Disabled  | Not Running |  
 voxl-flow-server         |    0.3.6  | Disabled  | Not Running |  
 voxl-imu-server          |    1.1.0  |  Enabled  |   Running   |     2.0%
 voxl-io-server           |    0.0.4  | Disabled  | Not Running |  
 voxl-lepton-server       |    1.3.3  | Disabled  | Not Running |  
 voxl-lepton-tracker      |    0.0.4  | Disabled  | Not Running |  
 voxl-logger              |    0.4.9  | Disabled  | Not Running |  
 voxl-mavcam-manager      |    0.5.7  |  Enabled  |   Running   |     0.0%
 voxl-mavlink-server      |    1.4.4  |  Enabled  |   Running   |     2.4%
 voxl-modem               |    1.1.3  | Disabled  | Not Running |  
 voxl-open-vins-server    |   0.2.83  | Disabled  | Not Running |  
 voxl-osd                 |    0.0.2  | Disabled  | Not Running |  
 voxl-portal              |    0.7.2  |  Enabled  |   Running   |     0.1%
 voxl-px4-imu-server      |    0.1.2  | Disabled  | Not Running |  
 voxl-px4                 |   1.14.0  |  Enabled  |   Running   |    15.7%
 voxl-qvio-server         |    1.1.1  |  Enabled  |   Running   |    14.4%
 voxl-rangefinder-server  |    0.1.4  | Disabled  | Not Running |  
 voxl-remote-id           |    0.0.9  | Disabled  | Not Running |  
 voxl-softap              |    0.3.2  | Disabled  | Not Running |  
 voxl-state-estimator     |    0.0.3  | Disabled  | Not Running |  
 voxl-static-ip           |    0.3.2  | Disabled  | Not Running |  
 voxl-streamer            |    0.7.5  |  Enabled  |   Running   |     0.0%
 voxl-tag-detector        |    0.0.4  | Disabled  | Not Running |  
 voxl-tflite-server       |    0.3.7  | Disabled  | Not Running |  
 voxl-time-sync           |    1.4.4  | Disabled  | Not Running |  
 voxl-uvc-server          |    0.1.7  | Disabled  | Not Running |  
 voxl-vision-hub          |   1.8.17  |  Enabled  |   Running   |     1.3%
 voxl-vrx                 |    1.1.3  | Disabled  | Not Running |  
 voxl-vtx                 |    1.1.3  | Disabled  | Not Running |  
 voxl-wait-for-fs         |    1.4.4  |  Enabled  |  Completed  |  



 voxl-version
--------------------------------------------------------------------------------
system-image: 1.8.02-M0054-14.1a-perf
kernel:       #1 SMP PREEMPT Mon Nov 11 22:08:01 UTC 2024 4.19.125
--------------------------------------------------------------------------------
hw platform:  M0054
mach.var:     1.0.0
--------------------------------------------------------------------------------
voxl-suite:   1.4.0
--------------------------------------------------------------------------------
Packages:
Repo:  http://voxl-packages.modalai.com/ ./dists/qrb5165/sdk-1.4/binary-arm64/
Last Updated: 2023-03-02 12:59:05
WARNING: repo file has changed since last update,
        packages may have originated from a different repo
List:
kernel-module-voxl-fsync-mod-4.19.125     1.0-r0
kernel-module-voxl-gpio-mod-4.19.125      1.0-r0
kernel-module-voxl-platform-mod-4.19.125  1.0-r0
libfc-sensor                              1.0.7
libmodal-cv                               0.5.16
libmodal-exposure                         0.1.3
libmodal-journal                          0.2.2
libmodal-json                             0.4.3
libmodal-pipe                             2.10.4
libqrb5165-io                             0.4.7
libvoxl-cci-direct                        0.2.3
libvoxl-cutils                            0.1.1
modalai-slpi                              1.1.19
mv-voxl                                   0.1-r0
qrb5165-bind                              0.1-r0
qrb5165-dfs-server                        0.2.0
qrb5165-imu-server                        1.1.0
qrb5165-rangefinder-server                0.1.4
qrb5165-slpi-test-sig                     01-r0
qrb5165-system-tweaks                     0.3.2
qrb5165-tflite                            2.8.0-2
voxl-bind-spektrum                        0.1.1
voxl-camera-calibration                   0.5.9
voxl-camera-server                        2.0.8
voxl-ceres-solver                         2:1.14.0-10
voxl-configurator                         0.9.4
voxl-cpu-monitor                          0.5.1
voxl-docker-support                       1.3.1
voxl-elrs                                 0.3.4
voxl-esc                                  1.4.8
voxl-feature-tracker                      0.5.2
voxl-flow-server                          0.3.6
voxl-fsync-mod                            1.0-r0
voxl-gphoto2-server                       0.0.10
voxl-gpio-mod                             1.0-r0
voxl-io-server                            0.0.4
voxl-jpeg-turbo                           2.1.3-5
voxl-lepton-server                        1.3.3
voxl-lepton-tracker                       0.0.4
voxl-libgphoto2                           0.0.4
voxl-libuvc                               1.0.7
voxl-logger                               0.4.9
voxl-mavcam-manager                       0.5.7
voxl-mavlink                              0.1.1
voxl-mavlink-server                       1.4.4
voxl-modem                                1.1.3
voxl-mongoose                             7.7.0-1
voxl-mpa-to-ros                           0.3.9
voxl-mpa-tools                            1.3.4
voxl-open-vins                            0.4.14
voxl-open-vins-server                     0.2.83
voxl-opencv                               4.5.5-2
voxl-osd                                  0.0.2
voxl-platform-mod                         1.0-r0
voxl-portal                               0.7.2
voxl-px4                                  1.14.0-2.0.85
voxl-px4-imu-server                       0.1.2
voxl-px4-params                           0.5.8
voxl-qvio-server                          1.1.1
voxl-remote-id                            0.0.9
voxl-reset-slpi                           0.0.1
voxl-state-estimator                      0.0.3
voxl-streamer                             0.7.5
voxl-suite                                1.4.0
voxl-tag-detector                         0.0.4
voxl-tflite-server                        0.3.7
voxl-utils                                1.4.4
voxl-uvc-server                           0.1.7
voxl-vision-hub                           1.8.17
voxl-vtx                                  1.1.3
voxl2-io                                  0.0.3
voxl2-system-image                        1.8.02-r0
voxl2-wlan                                1.0-r0
--------------------------------------------------------------------------------