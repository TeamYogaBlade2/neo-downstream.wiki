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