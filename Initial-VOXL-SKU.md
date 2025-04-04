**Initial SKU configuraton**

voxl-inspect-sku

family code:   MRB-D0006 (sentinel)
compute board: 4 (voxl2)
hw version:    2
cam config:    11
modem config:  22 (M0141 w/ Alfa Networks WiFi Dongle AWUS036EACS)
tx config:     9 (ghost)
extras config: 0 (none)
SKU:           MRB-D0006-4-V2-C11-T9-M22-X0

**Initial Camera Configuration:**

print-camera-configs

01 - ov7251 tracking ov7251 stereo
02 - ov7251 tracking
03 - ov7251 tracking ov7251 stereo imx214 hires
04 - ov7251 tracking imx214 hires
05 - pmd-tof ov7251 tracking
06 - D0005 Starling pmd-tof imx214 hires ov7251 tracking
08 - imx214
09 - pmd-tof
10 - ov7251 stereo
11 - D0006 Sentinel
12 - ov9782 stereo
13 - ov9782 stereo imx214 hires
14 - ov9782 stereo pmd-tof ov7251 tracking (copy)
15 - D0008 dual 9782 tracking
16 - pmd-tof ov7251 dual tracking imx214 hires
17 - D0010 pmd-tof imx412 hires ov7251 tracking ov9782 stereo
18 - D0008 triple ov9782
19 - D0005 without tof imx214 hires ov7251 tracking
20 - D0011 imx412 hires ar0144 tracking
21 - old C6
23 - D0010 without stereo
24 - pmd-tof LIOW2 (new TOF)
25 - dual ar0144
31 - D0013 COAX dual ar0144 tracking
32 - D0008 triple ov9782 rotated


voxl-print-family-table
MRB-D0014 starling-2
MRB-D0012 starling-2-max
MRB-D0005 starling
MRB-D0011 px4-autonomy-dev-kit
MRB-D0006 sentinel
MRB-D0008 fpv
MRB-D0010 D0010
MRB-D0013 stinger
MRB-D0015 D0015
MRB-D0001 m500
MCM-C0001 voxlcam
MRB-D0003 seeker
MRB-D0004 rb5-flight
MDK-F0001 flight-deck
MDK-F0002 voxl-deck
MDK-F0006 voxl2-flight-deck
TF-M0054 voxl2-test-fixture
TF-M0104 voxl2-mini-test-fixture
MCCA-M0054 voxl2-board-only
MCCA-M0104 voxl2-mini-board-only
MVX-T0001 MVX-T0001
MVX-R0001 MVX-R0001

voxl-print-board-table
1 - voxl1
2 - voxl-flight
3 - rb5
4 - voxl2
5 - flight-core-v2
6 - voxl2-mini
7 - voxl2-mini-vrx