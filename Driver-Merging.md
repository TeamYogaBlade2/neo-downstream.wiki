## Copy and fix Makefile

https://github.com/TeamYogaBlade2/neo-downstream/tree/downstream/aquaris-5/mediatek/platform/mt6589/kernel/drivers

- [x] accdet
- [x] auxadc
- [x] devapc
- [x] devinfo
- [x] dispsys
- [x] dual_ccci (missing asf)
- [ ] gdma
- [x] gpio (`CONFIG_MTK_FPGA` ?)
- [x] gpu
- [ ] hdmitx
- [x] i2c
- [x] jpeg (not in `drivers/misc/mediatek/Makefile`)
- [x] keypad
- [ ] ldvt
- [x] leds
- [x] m4u
- [x] masp
- [ ] met
- [x] mmc-host
- [ ] mt_etm
- [ ] nand
- [x] pmic_wrap
- [ ] pmt
- [ ] power
- [ ] power-loss-test
- [x] pwm
- [x] rtc
- [x] smi
- [x] sound
- [x] spi
- [ ] thermal
- [ ] touchpanel
- [x] uart
- [ ] usb11
- [x] usb20
- [x] vibrator
- [x] video
- [x] videocodec
- [ ] videox
- [x] wdt
***
- [x] flashlight

TODO: remove `MTK_` from source code (ex: `#ifdef MTK_SMARTBOOK_SUPPORT` )

```sh
for dir in drivers/misc/mediatek/*/; do; if [ -d "$dir" ]; then; echo "***** $dir *****"; make "$dir"; if [ $? -ne 0 ]; then; break; fi; fi; done
```

```sh
function gc() {ls $1 && cp -r ~/tmp/aquaris-5/mediatek/platform/mt6589/kernel/drivers/$1 ./$1/mt6589 && nano $1/mt6582/Makefile $1/mt6589/Makefile && git add -A && git commit -am "mt6589 driver: add $1" && git push}
```

```sh
$ diff a b
2a3,5
> btcvsd
> btif
> conn_soc/drv_wlan/mt_wifi/wlan/os/linux/hif/ahb
7c10
< gdma
---
> flashlight/src
11a15
> imgsensor/src
14d17
< ldvt
18c21
< met
---
> met/platform
20,21c23
< mt_etm
< nand
---
> mrdump
23d24
< pmt
25c26
< power-loss-test
---
> power_gs
32d32
< touchpanel
34d33
< usb11
39d37
< videox
```

```
./accdet/mt6582
./auxadc/mt6582
./btcvsd/mt6582
./btif/mt6582
./conn_soc/drv_wlan/mt_wifi/wlan/os/linux/hif/ahb/mt6582
./devapc/mt6582
./devinfo/mt6582
./dispsys/mt6582
./dual_ccci/mt6582
./flashlight/src/mt6582
./gpio/mt6582
./gpu/mt6582
./hdmitx/mt6582
./i2c/mt6582
./imgsensor/src/mt6582
./jpeg/mt6582
./keypad/mt6582
./leds/mt6582
./m4u/mt6582
./masp/mt6582
./met/platform/mt6582
./mmc-host/mt6582
./mrdump/mt6582
./pmic_wrap/mt6582
./power/mt6582
./power_gs/mt6582
./pwm/mt6582
./rtc/mt6582
./smi/mt6582
./sound/mt6582
./spi/mt6582
./thermal/mt6582
./uart/mt6582
./usb20/mt6582
./vibrator/mt6582
./video/mt6582
./videocodec/mt6582
./wdt/mt6582
```

```
Kconfig							      <
Kconfig.drivers						      <
Kconfig.kernel						      <
Makefile						      <
Makefile.custom						      <
accelerometer						      <
aee							      <
alsps							      <
boot							      <
btcvsd							      <
bthid							      <
btif							      <
cam_cal							      <
ccci							      <
ccmni							      <
chargepump						      <
cmmbdrv							      <
combo							      <
common_detect						      <
conn_soc						      <
dbg_dump						      <
dum-char						      |	gdma
eeprom							      <
eint							      <
emd_ctl							      <
extmd							      <
flashlight						      <
fmradio							      <
freqhopping						      <
gator-driver						      <
gps							      <
gyroscope						      <
hibcore							      <
hwmon							      <
imgsensor						      <
ion_drv							      <
kernel							      <
							      >	ldvt
lens							      <
magnetometer						      <
matv							      <
mhl							      <
mlog							      <
mmp							      <
mrdump							      <
mt_logger						      <
mtprof							      <
nfc							      <
partition						      <
							      >	pmt
power_gs						      |	power-loss-test
ram_console						      <
sched							      <
selinux_warning						      <
ssw							      <
sync							      <
							      >	touchpanel
							      >	usb11
wdk							      |	videox
xlog							      <
```