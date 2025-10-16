## Compare with downstream

```sh
git diff --stat neo/v3.4:arch/arm/mach-mt6582 downstream/aquaris-5:mediatek/platform/mt6589/kernel/core -- ':(exclude)d209/*' ':(exclude)sprout/*'
```