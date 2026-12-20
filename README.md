i# RTK-Survey

আমার সেট আপ এখনো পরীক্ষামূলক, Quectel LC29H মডিউল কমবেশি ৩৫ ডলার আর এন্টেনা ৬৫ ডলার মোট ১০০ ডলার প্রতি সেট। RTK এর জন্য ২ সেট ২০০ ডলার বা ২৫ হাজার টাকা। কিন্তু এর সাথে অন্তত দুটি মোবাইল ফোন লাগবে, ট্রাইপড, কেসিং ইত্যাদি লাগবে। মোবাইল ফোন দিয়ে বেস ষ্টেশন চালানো বাস্তবসম্মত নয়। এর জন্য ছোট সিঙ্গেল বোর্ড কম্পিউটার, পাওয়ার ও নেটওয়ার্ক লাগবে। একটি কার্যকর ব্যবস্থা উদ্ভাবনের আগে খরচের হিসাব দেয়া সম্ভব নয়।

তবে কেউ টাকা থাকলে রেডিমেড সিস্টেম সংগ্রহ করতে পারেন, মোটামুটি এন্ট্রি লেভেলের সম্পূর্ণ সেট (SingularXYZ Z1 Base Rover Kit) ২০০০ ডলারের মধ্যে।

## সবসময় কন্ট্রোল পয়েন্ট সার্ভে মোডে পয়েন্ট নিতে হবে

## Configuration Methods
## Configuration Menus


## singularpad   Apk [ সোহেল ভাই মনোয়ার]

## Surpad 4.2 apk [ মোবাইল দিয়েও প্রেকটিস করা যা]


## Base Station-এর চূড়ান্ত চেকলিস্ট কাজ অবস্থা

mode chack-- $PQTMCFGRCVRMODE,R*32 [ module কোন অবস্থ্য় আছে চ্যাক করা ]

rover mode on -- $PQTMCFGRCVRMODE,W,1*2A

base mode on-- $PQTMCFGRCVRMODE,W,2*29 [ responce - 2 ok

save -- $PQTMSAVEPAR*5A

Firmware পরীক্ষা -- $PQTMVERNO*58

Default Restore all-- $PQTMRESTOREPAR*13

Survey-in-- $PQTMCFGSVIN,W,1,360,1.0,0,0,0*0D

Base Coordinate chack -- $PQTMCFGSVIN,R*26

Fixed Coordinate 

MSM7 -- $PAIR432,1*22

RTCM 1005 -- $PAIR434,1*24

Ephemeris -- $PAIR436,1*26 

Configuration Save

RTCM Output পরীক্ষা

Rover Connection

RTK FIX পরীক্ষা



<!--[profile](./RTK.jpeg)-->
<img src="RTK.jpeg" width="600"/>


<!--[profile](./bm.jpg)-->
<img src="bm.jpg" width="600"/>

## Trilateration সম্পর্কে জান্তে হবে।

# RTK command


$PQTMRESTOREPAR*13

$PQTMSAVEPAR*5A

## GNSS System Select (কোন স্যাটেলাইট ব্যবহার করবে) এই সফটওয়্যারে তুমি GNSS module-এ PMTK / PQTM কমান্ড দাও



$PQTMGNSSSELECT,1*hh   // GPS only

$PQTMGNSSSELECT,2*hh   // GLONASS

$PQTMGNSSSELECT,3*hh   // GPS+GLONASS

$PQTMGNSSSELECT,7*hh   // All (GPS+GLONASS+BeiDou+Galileo)

## RTCM Output enable (সবচেয়ে গুরুত্বপূর্ণ)

## Survey-in (Auto position)


(1) $PQTMSURVEY,1,<time>,<accuracy>*xx

(2) $PQTMSURVEY,1,300,1.0*xx

👉 মানে:
1 = Start Survey-in
300 = 300 seconds (5 min)
1.0 = 1 meter accuracy limit

<!--[profile](./g.jpg)-->
<img src="g.jpg" width="600"/>


## Geolocate

## 100% PPP RtK দিয়ে [ সুহেল sir] 
## NMEA Sentence to ppp
##. ubx file এর ভিতরে Rxm raw data থাকে এবং RXM raw measurement (PPP/PPK-এর জন্য গুরুত্বপূর্ণ)

(2) configure GNSS massages

(11) turn off all massage [ অব্যশই বন্দ করতে হবে ]  এটা করা হয় যাতে GNSS receiver অপ্রয়োজনীয় message পাঠানো বন্ধ করে।

(12) Reset to ppp Loggine Defoult ( NMEAX5+Rx) [ এটা করলে PPP-এর জন্য দরকারি data configuration default ভাবে সেট হয়।ঠিকভাবে enable হয়, যাতে পরে RINEX বানানো যায় এবং PPP process করতে সুবিধা হয়। 

(x) exit

(x) exit

(b) exit Bluetooth Echo mode [ অব্যশই বন্দ করতে হবে]

## Enable এবং টাইম সেট করতে হবে 

Log to microSD: Enabled

19:50:05.362 2) Set max logging time: 120 minutes

19:50:05.362 3) Set max log length: 120 minutes

19:50:05.372 5) Log Antenna Reference Position from RTCM 1005/1006: Enabled

## . ubx file কে RINEX convert 

https://github.com/tomojitakasu/RTKLIB

## PPP upload file .obs 

sing:- https://webapp.csrs-scrs.nrcan-rncan.gc.ca/geod/account-compte/login.php

ppp upload:- https://webapp.csrs-scrs.nrcan-rncan.gc.ca/geod/tools-outils/ppp.php

<!--[profile](./B.jpg)-->
<img src="B.jpg" width="600"/>

## BM Polash

Projected Coordinate (UTM-WGS84)

UTM Zone--- 46R

Easting (m)--- 332121.2744

Northing (m)--- 2779388.7480


Geographical Coordinate (WGS84)

Latitude ----- 250715.8247

Longitude ---- 912005.5057

Ellipsoid Height (m)---    -41.0652

## base 100% custer 
-------- Configure Base----

7) Toggle NTRIP Server: Enabled
8) Select NTRIP server index: 1
9) Set Caster Host / Address 1: caster.rtkbd.com
10) Set Caster Port 1: 2101
 11) Set Caster User 1: jahid
12) Set Caster User PW 1: 
13) Set Mountpoint 1:
RTKBD-JAHID
14) Set Mountpoint PW 1: 1234
15) Set RTCM Message Rates
16) Select survey-in radio: WiFi
----------------------_--------------------------
3) Reset to Low Bandwidth Link (1074/84/94/124 0.5Hz & 1005/230 0.1Hz) [ reset করতে হবে ]

 16) Select survey-in radio: WiFi { এখানে wifi রাখতে হবে ]



_-------------------(6) Configure WiFi---------

Configure device via WiFi Access Point or connect to WiFi: WiFi [ wifi রাখতে হবে]
12:55:43.496 c) Captive Portal: Enabled
12:55:43.496 m) MDNS: Enabled

---------------(1) Configure GNSS Receiver----

3) Set dynamic model: Stationary [ Stationary করতে হবে অন্য কিছু থাকতে পারে]
৩ এর বিতরে 2) Stationary করে রাখতে হবে




Caster Account Details:

host: caster.rtkbd.com

port: 2101

user: rezaul

password: 1234

Mountpoint: RTKBD-REZAUL

## [5/24, 2:26 PM] RTK Vaiya monuar suhel: বেস মোড

$PQTMCFGRCVRMODE,W,2*29 -- base

$PQTMSAVEPAR*5A -- save

$PQTMSRR*4B -- reboot

$PQTMCFGSVIN,W,2,0,0,<ECEF_X>,<ECEF_Y>,<ECEF_Z>cksum

## [5/24, 2:27 PM] RTK Vaiya monuar suhel: রোভার মোড
$PQTMCFGRCVRMODE,W,1*2A -- rover

$PQTMSAVEPAR*5A --save

$PQTMSRR*4B -- reboot


# RTK Pole Hight

5'-8.50--- 1.7399

6'-10.50---  2.0955

## Short cut

<!--[profile](./s.jpg)-->
<img src="s.jpg" width="600"/>

https://drive.google.com/drive/u/1/mobile/folders/1YPg0sOSHb_SLV78Zd2ExsCINHO22fOEh

## RTK সুহেল sir

<!--[profile](./rtk.jpg)-->
<img src="rtk.jpg" width="600"/>
