## Compare with downstream

```sh
git diff --stat neo/v3.4:arch/arm/mach-mt6582 downstream/aquaris-5:mediatek/platform/mt6589/kernel/core -- ':(exclude)d209/*' ':(exclude)sprout/*'
```

## Sprout patches

https://github.com/TeamYogaBlade2/neo-downstream/compare/aosp-common/deprecated/android-3.4...aosp-mtk/android-mediatek-sprout-3.4-kitkat-mr2

## Kconfig

aosp-mtk | downstream
-------- | ----------
`arch/arm/mach-mt6589/Kconfig` | `mediatek/platform/mt6589/kernel/Kconfig/Board`
`drivers/misc/mediatek/Kconfig` | `mediatek/kernel/Kconfig`
`drivers/misc/mediatek/Kconfig.drivers` | `mediatek/platform/mt6589/kernel/Kconfig/Drivers`
`drivers/misc/mediatek/Kconfig.kernel` | `mediatek/platform/mt6589/kernel/Kconfig/Kernel`
`arch/arm/Kconfig` | `mediatek/platform/mt6589/kernel/Kconfig/Platform`
unknown | `kernel/sound/soc/mediatek/Kconfig`
unknown | `mediatek/kernel/drivers/mtkpasr/Kconfig`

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

## PVR driver rev

repo | PVRVERSION_BRANCHNAME | PVRVERSION_BUILD
- | - | - | -
bq/aquaris-5 | 1.12 | 2824438
bq/aquaris-5HD | 1.12 | 2701748
dhohasaizo/acer_v370_kk | 1.12 | 2824438
hyperion70/tinno89_wet_kk | 1.12 | 2824438