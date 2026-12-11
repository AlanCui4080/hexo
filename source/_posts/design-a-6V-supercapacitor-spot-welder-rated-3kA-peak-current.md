---
title: Design a 6V supercapacitor Spot Welder rated 3kA peak current
tags: []
categories:
date: 2026-12-11 11:32:41
---

Since I need some to make battery packs for my radio station during field operation, I have to get a spot welder. However, it seems that many designers of such devices rely on "redneck-style" engineering methods. Therefore, this article will introduce an design based on analysis.

---

![](https://asset.alancui.cc/design-a-6V-supercapacitor-spot-welder-rated-3kA-peak-current-peak-pcba.jpg)


### Design

Firstly, we will use two 3V 3000F supercapacitors in series, with a total rated voltage of 6V, which is an ideal voltage for a peak current of 3kA. And the IPLU300N04S4R8 was selected as the switching FET, chosen for its TOLL package and broad SOA. To keep the PCB footprint under 10cm x 10cm, I opted for an 8 parallel configuration. Then equipped each FET with its own dedicated totem pole driver stage. Unlike other designs, eight MBR20100CT flywheeling diodes was placed rather than placing TVS diodes to absorb the voltage spikes caused by back-EMF. A copper busbar is pressed directly onto the opposite side of the PCB to the MOSFETs, and at least 40 vias are used for each MOSFET/diode to connect to the downside, thereby minimizing internal resistance.

Let's do the calculation, this design specifies a turn on time of 1µs and a turn off time of 100µs to prevent Vds overvoltage caused by backEMF from the welding leads. In a worst scenario, the SOA in the datasheet at 100us with 6Vds, the maximum allowable Id per FET is 600A, resulting in a total capacity of approximately 5kA for this 8-FET array. Furthermore, since a spot welder operates on the principle of Joule heating, the MOSFETs are virtually never subjected to the full supply voltage and the peak pulse current simultaneously. So our FETs may be nerver damaged due to die overheat or bonding wire failure. Then take look at the diodes, The peak forward surge current 8.3 ms single half sine-wave superimposed on rated load is 150A per diode, resulting 1200A in total, but for our situation, the pulse won't lasts miliseconds, so we should caculate the exact Ifsm with I/sqrtT formular, for a 50us pulse, that's about 4.3kA, which is quite enough for our design.

### Result

As what you can see, with 6V charged on the capacitor, the maximum voltage spike is limited to about 15V which is much safe for our MOSFETs, and the high current capacity resulting that only 8ms required for soldering a 0.2mm niclke tape on a can.

![](https://asset.alancui.cc/design-a-6V-supercapacitor-spot-welder-rated-3kA-peak-current-peakvds.png)

![](https://asset.alancui.cc/design-a-6V-supercapacitor-spot-welder-rated-3kA-peak-current-result.jpg)
