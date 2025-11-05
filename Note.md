## DeviceTree

MT6580 uses dtsi.

https://github.com/pmsourcedump/linux-wiko-lenny2/blob/master/arch/arm/boot/dts/mt6580.dtsi

## Compare with downstream

```sh
git diff --stat neo/v3.4:arch/arm/mach-mt6582 downstream/aquaris-5:mediatek/platform/mt6589/kernel/core -- ':(exclude)d209/*' ':(exclude)sprout/*'
```

## Sprout patches

https://github.com/TeamYogaBlade2/neo-downstream/compare/aosp-common/deprecated/android-3.4...aosp-mtk/android-mediatek-sprout-3.4-kitkat-mr2

## paths

aosp-mtk | downstream
-------- | ----------
`arch/arm/mach-mt6589/Kconfig` | `mediatek/platform/mt6589/kernel/Kconfig/Board`
`drivers/misc/mediatek/Kconfig` | `mediatek/kernel/Kconfig`
`drivers/misc/mediatek/Kconfig.drivers` | `mediatek/platform/mt6589/kernel/Kconfig/Drivers`
`drivers/misc/mediatek/Kconfig.kernel` | `mediatek/platform/mt6589/kernel/Kconfig/Kernel`
`arch/arm/Kconfig` | `mediatek/platform/mt6589/kernel/Kconfig/Platform`
unknown | `kernel/sound/soc/mediatek/Kconfig`
unknown | `mediatek/kernel/drivers/mtkpasr/Kconfig`

aosp-mtk | downstream
-------- | ----------
`include` | `mediatek/kernel/include`
`drivers/misc/mediatek` | `mediatek/kernel/drivers`
`arch/arm/mach-mt6589` | `mediatek/platform/mt6589/kernel/core`
`drivers/misc/mediatek/kernel` | `mediatek/kernel/kernel`
`drivers/misc/mediatek/[driver]/mt6589` | `mediatek/platform/mt6589/kernel/drivers`
`arch/arm/mach-mt6582/[board]` | `mediatek/custom/[board,mt6589,common]/kernel`


## Auto push

```sh
while read line; do
  git push origin [remote source]/${line}:refs/heads/[target prefix]/${line}
done << EOS
cm-11.0
cm-12.0
cm-12.1
cm-14.0
lineage-15.1
and-more-branches
EOS
```

## downstream kernel versions

- 3.4.5
- 3.4.16
- 3.4.67

| Repository | VERSION | PATCHLEVEL | SUBLEVEL | EXTRAVERSION | NAME | Makefile Link |
|------------|---------|------------|----------|--------------|--------------------------|-------------------------|
| bq/aquaris-5 | 3 | 4 | 67 | (空) | Saber-toothed Squirrel | [Makefile](https://github.com/bq/aquaris-5/blob/bc1d0d0e35c969670e2d869001be944ad0c9c5e5/kernel/Makefile) |
| bq/aquaris-5hd | 3 | 4 | 67 | (空) | Saber-toothed Squirrel | [Makefile](https://github.com/bq/aquaris-5HD/blob/1b08ad7554a863adb3eb2f8ec255c46f82571d94/kernel/Makefile) |
| TeamYogaBlade2/android_kernel_lenovo_b8000-jellybean_osc | 3 | 4 | 5 | (空) | Saber-toothed Squirrel | [Makefile](https://github.com/TeamYogaBlade2/android_kernel_lenovo_b8000-jellybean_osc/blob/2b134a8e223ecf90cd0c7d7b898c230ade334a69/kernel/Makefile) |
| dragonpt/android_kernel_asus_me173x_new | 3 | 4 | 5 | (空) | Saber-toothed Squirrel | [Makefile](https://github.com/dragonpt/android_kernel_asus_me173x_new/blob/cb941d654d06bb1d1430132bac27e77b88981dcd/kernel/Makefile) |
| dragonpt/android_kernel_asus_me173x | 3 | 4 | 5 | (空) | Saber-toothed Squirrel | [Makefile](https://github.com/dragonpt/android_kernel_asus_me173x/blob/e79043eae4cec0ead9e78a20014274a61805824b/kernel/Makefile) |
| kashifmin/KashKernel_4.2 | 3 | 4 | 16 | (空) | Saber-toothed Squirrel | [Makefile](https://github.com/kashifmin/KashKernel_4.2/blob/3af19dbb1077b78f3db39563853461bfe4964ff6/kernel/Makefile) |
| @dhohasaizo/Acer_E2_3.4.5-9- | 3 | 4 | 5 | (空) | Saber-toothed Squirrel | [Makefile](https://github.com/dhohasaizo/Acer_E2_3.4.5-9-/blob/38c0f6f8b1370238efa63c56f40212c1a4400a7c/kernel/Makefile) |
| hyperion70/iq451_mt6589 | 3 | 4 | 5 | (空) | Saber-toothed Squirrel | [Makefile](https://github.com/hyperion70/iq451_mt6589/blob/b5c1e0cbfe98a6295d1984bd1154be9964ac6b67/kernel/Makefile) |
| sandymanu/CM11_a250_kernel | 3 | 4 | 5 | (空) | Saber-toothed Squirrel | [Makefile](https://github.com/sandymanu/CM11_a250_kernel/blob/6c3abc717675e1df1240df0a45f24c0a8764a5f8/kernel/Makefile) |
| chrmhoffmann/android_kernel_wiko_stairway | 3 | 4 | 5 | (空) | Saber-toothed Squirrel | [Makefile](https://github.com/chrmhoffmann/android_kernel_wiko_stairway/blob/d8724c3e5f9c269f790a8a40bb640ccfb653e353/kernel/Makefile) |
| hyperion70/tinno89_wet_kk | 3 | 4 | 67 | (空) | Saber-toothed Squirrel | [Makefile](https://github.com/hyperion70/tinno89_wet_kk/blob/5e550e7c2a90e327141247140e082be2599e967b/kernel/Makefile) |
| dhohasaizo/acer_v370_kk | 3 | 4 | 67 | (空) | Saber-toothed Squirrel | [Makefile](https://github.com/dhohasaizo/acer_v370_kk/blob/600ee30d5231dd1d67425c5a8a7d86296234c7c6/kernel/Makefile) |
| sandymanu/A117_MT6589_kernel | 3 | 4 | 5 | (空) | Saber-toothed Squirrel | [Makefile](https://github.com/sandymanu/A117_MT6589_kernel/blob/d9571f625d449077b5f7243e366995d5f17b3c3a/kernel/Makefile) |

https://github.com/copilot/share/c27e50a8-0ae4-8cb0-9810-4801240969c3

## ALPS version

https://github.com/search?q=%22MTK_PLATFORM+%3D+MT6589%22+%22MTK_BUILD_VERNO+%3D+%22&ref=opensearch&type=code&p=1

```js
JSON.stringify(Array.from(document.querySelector('div[data-testid="results-list"]').children).map(e => {
    i=Array.from(e.querySelectorAll('tr[role="row"]')).map(c => c.getElementsByClassName('blob-code')[0]?.textContent ?? '').filter(t => {
        return t.startsWith('MTK_BUILD_VERNO = ') || t.startsWith('MTK_PLATFORM = ')
    }).sort()
    e.getElementsByClassName('octicon-unfold')[0]?.parentElement.click()
    return [e.querySelectorAll('a[aria-keyshortcuts="Alt+ArrowUp"]')[0].href.replace('https://github.com/', ''), i[0], i[1]]}))
```

```json
[
  [
    "hyperion70/iq451_mt6589",
    "MTK_BUILD_VERNO = ALPS.JB2.MP.V1.2",
    "MTK_PLATFORM = MT6589",
  ],
  [
    "kashifmin/KashKernel_4.2",
    "MTK_BUILD_VERNO = ALPS.JB2.MP.V1.2",
    "MTK_PLATFORM = MT6589",
  ],
  [
    "PaoloW8/kernel_ZOPO",
    "MTK_BUILD_VERNO = ALPS.JB2.MP.V1.3",
    "MTK_PLATFORM = MT6589",
  ],
  [
    "blackrebel75/android_device_huawei_g700",
    "MTK_BUILD_VERNO = ALPS.L1.MP12.V1.2_WT6589.WE.L1",
    "MTK_PLATFORM = MT6589",
  ],
  [
    "slfl/HUAWEI89_WE_KK_610",
    "MTK_BUILD_VERNO = ALPS.KK1.MP5.V1.3",
    "MTK_PLATFORM = MT6589",
  ],
  [
    "PaoloW8/kernel_ZOPO",
    "MTK_BUILD_VERNO = ALPS.JB2.MP.V1.3",
    "MTK_PLATFORM = MT6589",
  ],
  [
    "dragonpt/android_kernel_asus_me173x_new",
    "MTK_BUILD_VERNO = ALPS.JB2.MP.V1.3",
    "MTK_PLATFORM = MT6589",
  ],
  [
    "lenovo-a3-dev/android_kernel_lenovo_mt8389",
    "MTK_BUILD_VERNO = ALPS.JB2.MP.V1",
    "MTK_PLATFORM = MT6589",
  ],
  [
    "devbis/Jiayu-G4",
    "MTK_BUILD_VERNO = ALPS.JB2.MP.V1.3",
    "MTK_PLATFORM = MT6589",
  ],
  [
    "CoreJiayuG4/G4",
    "MTK_BUILD_VERNO = ALPS.JB2.MP.V1.3",
    "MTK_PLATFORM = MT6589",
  ],
  [
    "chongbo2013/patchrom_n828",
    "MTK_BUILD_VERNO = ALPS.JB2.MP.V1.2",
    "MTK_PLATFORM = MT6589",
  ],
  [
    "wuxianlin/MIUI_patchrom_A5300",
    "MTK_BUILD_VERNO = ALPS.JB2.MP.V1.2",
    "MTK_PLATFORM = MT6589",
  ],
  [
    "dragonpt/android_kernel_asus_me173x",
    "MTK_BUILD_VERNO = ALPS.JB2.MP.V1.3",
    "MTK_PLATFORM = MT6589",
  ],
  [
    "sounddrill31/dump_device_micromax_a109",
    "MTK_BUILD_VERNO = ALPS.KK1.MP5.V1.5",
    "MTK_PLATFORM = MT6589",
  ],
  [
    "RaNd250/aosp_4.2.1",
    "MTK_BUILD_VERNO = ALPS.JB2.MP.V1.3",
    "MTK_PLATFORM = MT6589",
  ],
  [
    "blackrebel75/HUAWEI89_WE_KK_700",
    "MTK_BUILD_VERNO = ALPS.KK1.MP5.V1.3",
    "MTK_PLATFORM = MT6589",
  ],
  [
    "kashifmin/KashKernel_MT6589",
    "MTK_BUILD_VERNO = ALPS.JB2.MP.V1.2",
    "MTK_PLATFORM = MT6589",
  ],
  [
    "YXJJ/patchrom_A830",
    "MTK_BUILD_VERNO = ALPS.JB2.MP.V1",
    "MTK_PLATFORM = MT6589",
  ],
  [
    "ghbhaha/PatchRom_ColorOS_A920W",
    "MTK_BUILD_VERNO = ALPS.JB2.MP.V1.2",
    "MTK_PLATFORM = MT6589",
  ],
  [
    "lenovo-a3-dev/android_kernel_lenovo_mt8389",
    "MTK_BUILD_VERNO = ALPS.JB2.MP.V1",
    "MTK_PLATFORM = MT6589",
  ],
  [
    "slfl/HUAWEI89_WE_KK_700",
    "MTK_BUILD_VERNO = ALPS.KK1.MP5.V1.3",
    "MTK_PLATFORM = MT6589",
  ],
  [
    "kashifmin/KashKernel-MT6589",
    "MTK_BUILD_VERNO = ALPS.JB2.MP.V1.2",
    "MTK_PLATFORM = MT6589",
  ],
  [
    "kashifmin/KashKernel_MT6589",
    "MTK_BUILD_VERNO = ALPS.JB2.MP.V1.2",
    "MTK_PLATFORM = MT6589",
  ],
  [
    "kashifmin/KashKernel_MT6589",
    "MTK_BUILD_VERNO = ALPS.JB2.MP.V1.2",
    "MTK_PLATFORM = MT6589",
  ],
  [
    "kashifmin/KashKernel_4.2",
    "MTK_BUILD_VERNO = ALPS.JB2.MP.V1.2",
    "MTK_PLATFORM = MT6589",
  ],
  [
    "kashifmin/KashKernel_4.2",
    "MTK_BUILD_VERNO = ALPS.JB2.MP.V1.2",
    "MTK_PLATFORM = MT6589",
  ],
  [
    "PaoloW8/kernel_ZOPO",
    "MTK_BUILD_VERNO = ALPS.JB2.MP.V1.3",
    "MTK_PLATFORM = MT6589",
  ],
]
```

## PVR driver rev

repo | PVRVERSION_BRANCHNAME | PVRVERSION_BUILD
--- | --- | ---
bq/aquaris-5 | 1.12 | 2824438
bq/aquaris-5HD | 1.12 | 2701748
dhohasaizo/acer_v370_kk | 1.12 | 2824438
hyperion70/tinno89_wet_kk | 1.12 | 2824438

https://github.com/search?q=%22%23define+PVRVERSION_BUILD%22+mt6589&ref=opensearch&type=code

```js
JSON.stringify(b.map(e => {
    i=e.querySelectorAll('tr[role="row"]')
    return [e.querySelectorAll('a[aria-keyshortcuts="Alt+ArrowUp"]')[0].href.replace('https://github.com/', ''), i[0].getElementsByTagName('td')[1].textContent, i[1].getElementsByTagName('td')[1].textContent]}))
```

```json
[
  [
    "varunchitre15/MT6589_kernel_source",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "Dr-Shadow/android_kernel_mt6589",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "keesj/alps-fairphone-gpl",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "chrmhoffmann/android_kernel_wiko_stairway",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "hyperion70/iq451_mt6589",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "kashifmin/KashKernel_4.2",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "lenovo-a3-dev/android_kernel_lenovo_mt8389",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "kashifmin/KashKernel_MT6589",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "TeamYogaBlade/lenovo_b6000-8000_kernel_source",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "MasterAwesome/A820_kernel",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "PaoloW8/kernel_ZOPO",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "kashifmin/a116_kernel",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "MasterAwesome/A820_kernel",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "CoreJiayuG4/G4",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "kashifmin/a116_kernel",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "GuneetAtwal/Blaze.Kernel-MT6589",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "neomanu/NeoKernel-MT6589-A116",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "chrmhoffmann/android_kernel_fp_FP1",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "Red--Code/mt6589_kernel_3.4.67",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "aomp/KashKernel_MT6589",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "devbis/Jiayu-G4",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "Banjo0917/YONIP_A919i_MT6589_Kernel",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "MaciejMalczyk/android_kernel_lenovo_mt8389",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "sounddrill31/android_kernel_mt6589",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "DerTeufel/android_kernel_mt6589",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "WikoGeek-Unofficial/android_kernel_wiko_mt6589",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "kashifmin/BLU_LIFE_ONE",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "PrasannaC/NeoKernel-MT6589-A116",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "TeamYogaBlade2/android_kernel_lenovo_b8000_test",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "TeamYogaBlade2/android_kernel_lenovo_b8000_linux4.4-kitkat",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "dhohasaizo/Acer_E2_3.4.5-9-",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "enggmind/android_kernel_mt6589",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "yogeshvernekr/KashKernel_MT6589",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "sub77-mtk/KashKernel_MT6589",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "dragonpt/KashKernel_MT6589",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "ritugupta22/lenovo-P780",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "ritugupta22/lenovo-P780",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "daltonfury42/lenovo-P780",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "daltonfury42/lenovo-P780",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "dragonpt/android_kernel_ousheng_V9",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "sandymanu/A117_MT6589_kernel",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "SiddheshK15/android_kernel_a117_jb",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "luckasfb/G4",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "DerTeufel/G4",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "moto-penangf/android_kernel_a117_jb",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "noobas1937/android_kernel_lenovo_p780",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "TeamYogaBlade2/android_kernel_lenovo_b8000-jellybean_osc",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "kashifmin/MT6589_kernel_source",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "slfl/HUAWEI89_WE_JB2_610",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "dragonpt/Kernel_Asus_Memo_Pad_HD7",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "noobas1937/android_kernel_lenovo_p780-CN",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "dragonpt/android_kernel_ousheng_V9",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "seinlin/memo-HD7-alps_asus",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "sandymanu/A117_MT6589_kernel",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "SiddheshK15/android_kernel_a117_jb",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "dragonpt/KashKernel-MT6589",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "dragonpt/YONIP_MT6589_KERNEL",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "kashifmin/YONIP_MT6589_KERNEL",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "PrasannaC/KashKernel-MT6589",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "kashifmin/KashKernel-MT6589",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "coltox/alps-fairphone-gpl",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "YuxuanZuo/android_kernel_huawei_mt6589",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "Shr3ps/kernel_acer_a1-810_MT8125",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "rawmind/MT6589_kernel_source",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "laotie/MT6589_kernel_source",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "bmatichuk/KashKernel_4.2",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "dragonpt/alps-fairphone-gpl",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "enggmind/alps-fairphone-gpl",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "sparkmbox/kernel_acer_a1-810_MT8125",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "thiz11/mediatek",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "wangyx0055/MT6589_kernel_source",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "olerem/MT6589_kernel_source",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "minstrelsy/iq451_mt6589",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "iNarcissuss/KashKernel_4.2",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "Yaghiyah/MT6589_kernel_source",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "cewatkins/iq451_mt6589",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "DereckySany/MT6589_kernel_source",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "LJohnson2484/android_kernel_11",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "moto-penangf/android_kernel_a117_jb",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "blackrebel75/HUAWEI89_WE_JB_700",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "z3ntu/android_kernel_fairphone_FP1",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "dippyshere/lenovo-S6000-osc",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "TeamYogaBlade2/iq451_mt6589",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2204701"
  ],
  [
    "bq/aquaris-5HD",
    "#define PVRVERSION_BRANCHNAME       \"1.12\"",
    "#define PVRVERSION_BUILD             2701748"
  ],
  [
    "devbis/aquaris-5HD",
    "#define PVRVERSION_BRANCHNAME       \"1.12\"",
    "#define PVRVERSION_BUILD             2701748"
  ],
  [
    "TeamYogaBlade2/android_kernel_lenovo_b8000-kitkat_osc",
    "#define PVRVERSION_BRANCHNAME       \"1.12\"",
    "#define PVRVERSION_BUILD             2701748"
  ],
  [
    "MediaDeb/aquaris-5HD",
    "#define PVRVERSION_BRANCHNAME       \"1.12\"",
    "#define PVRVERSION_BUILD             2701748"
  ],
  [
    "dragonpt/android_kernel_asus_me173x_new",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2564405"
  ],
  [
    "dragonpt/android_kernel_asus_me173x",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2564405"
  ],
  [
    "cakehonolulu/android_kernel_bq_Aquaris5HD",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2564405"
  ],
  [
    "Shr3ps/android_kernel_acer_V370_MT6589",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2564405"
  ],
  [
    "sandymanu/CM11_a250_kernel",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2564405"
  ],
  [
    "sandymanu/CM11_a250_kernel",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2564405"
  ],
  [
    "sandymanu/android_kernel_micromax_a117",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2564405"
  ],
  [
    "mb-14/Xperia_C_Kernel",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2564405"
  ],
  [
    "sandymanu/android_kernel_micromax_a117",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2564405"
  ],
  [
    "jmpfbmx/android_kernel_bq_Aquaris5HD",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2564405"
  ],
  [
    "SouceCalve/android_kernel_asus_me173x_new",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2564405"
  ],
  [
    "Shr3ps/android_kernel_acer_E380_MT6589",
    "#define PVRVERSION_BRANCHNAME       \"1.9\"",
    "#define PVRVERSION_BUILD             2564405"
  ],
  [
    "bq/aquaris-5",
    "#define PVRVERSION_BRANCHNAME       \"1.12\"",
    "#define PVRVERSION_BUILD             2824438"
  ],
  [
    "irusanov/Lenovo_A820_kernel_kk",
    "#define PVRVERSION_BRANCHNAME       \"1.12\"",
    "#define PVRVERSION_BUILD             2824438"
  ],
  [
    "slfl/HUAWEI89_WE_KK_610",
    "#define PVRVERSION_BRANCHNAME       \"1.12\"",
    "#define PVRVERSION_BUILD             2824438"
  ],
  [
    "andreya108/bindu-kernel-mediatek",
    "#define PVRVERSION_BRANCHNAME       \"1.12\"",
    "#define PVRVERSION_BUILD             2824438"
  ],
  [
    "hyperion70/tinno89_wet_kk",
    "#define PVRVERSION_BRANCHNAME       \"1.12\"",
    "#define PVRVERSION_BUILD             2824438"
  ],
  [
    "ctpelok73/a117-MMX",
    "#define PVRVERSION_BRANCHNAME       \"1.12\"",
    "#define PVRVERSION_BUILD             2824438"
  ],
  [
    "bq/aquaris-5.7",
    "#define PVRVERSION_BRANCHNAME       \"1.12\"",
    "#define PVRVERSION_BUILD             2824438"
  ],
  [
    "chrmhoffmann/s9086b_wet_kk",
    "#define PVRVERSION_BRANCHNAME       \"1.12\"",
    "#define PVRVERSION_BUILD             2824438"
  ],
  [
    "dhohasaizo/acer_v370_kk",
    "#define PVRVERSION_BRANCHNAME       \"1.12\"",
    "#define PVRVERSION_BUILD             2824438"
  ],
  [
    "vo-1/iocean-X7-3.4.67-KK-kernel",
    "#define PVRVERSION_BRANCHNAME       \"1.12\"",
    "#define PVRVERSION_BUILD             2824438"
  ],
  [
    "slfl/HUAWEI89_WE_KK_700",
    "#define PVRVERSION_BRANCHNAME       \"1.12\"",
    "#define PVRVERSION_BUILD             2824438"
  ],
  [
    "blackrebel75/HUAWEI89_WE_KK_700",
    "#define PVRVERSION_BRANCHNAME       \"1.12\"",
    "#define PVRVERSION_BUILD             2824438"
  ],
  [
    "Mirenia20/test",
    "#define PVRVERSION_BRANCHNAME       \"1.12\"",
    "#define PVRVERSION_BUILD             2824438"
  ],
  [
    "Mirenia20/test",
    "#define PVRVERSION_BRANCHNAME       \"1.12\"",
    "#define PVRVERSION_BUILD             2824438"
  ],
  [
    "kashifmin/tinno89_wet_kk",
    "#define PVRVERSION_BRANCHNAME       \"1.12\"",
    "#define PVRVERSION_BUILD             2824438"
  ],
  [
    "SiddheshK15/s9086b_wet_kk",
    "#define PVRVERSION_BRANCHNAME       \"1.12\"",
    "#define PVRVERSION_BUILD             2824438"
  ],
  [
    "sounddrill31/A109-Kernel",
    "#define PVRVERSION_BRANCHNAME       \"1.12\"",
    "#define PVRVERSION_BUILD             2824438"
  ],
  [
    "Tonygris/aquaris-5.7",
    "#define PVRVERSION_BRANCHNAME       \"1.12\"",
    "#define PVRVERSION_BUILD             2824438"
  ],
  [
    "mildsunrise/aquaris-5",
    "#define PVRVERSION_BRANCHNAME       \"1.12\"",
    "#define PVRVERSION_BUILD             2824438"
  ],
  [
    "dragonpt/tinno89_wet_kk",
    "#define PVRVERSION_BRANCHNAME       \"1.12\"",
    "#define PVRVERSION_BUILD             2824438"
  ],
  [
    "astraube/kernel_w200_kk_4.4.2_3.4.67_mt6589",
    "#define PVRVERSION_BRANCHNAME       \"1.12\"",
    "#define PVRVERSION_BUILD             2824438"
  ],
  [
    "andr7e/acer_v370_kk",
    "#define PVRVERSION_BRANCHNAME       \"1.12\"",
    "#define PVRVERSION_BUILD             2824438"
  ]
]
```