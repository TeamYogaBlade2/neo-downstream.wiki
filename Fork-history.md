WIP

# mainline

## stable (v3.4)

from `76e10d158efb6d4516018846f60c2ab5501900bc`

### aosp-common (`deprecated/android-3.4`)

#### mediatek (KitKat v3.4)

## stable (v3.10)

```
neo-downstream.git$ git log --all --graph --decorate --oneline --simplify-by-decoration --pretty=format:'%C(auto)%H%Creset -%C(bold yellow)%d%Creset %s' --no-merges
* 0ca4bf51323a447f8301fcc1ad51ed1b3188ea3f - (aosp-common/deprecated/android-3.10) net: Set sk_prot_creator when cloning sockets to the right proto
| * 40bb591cb6abaf540bf9a988e3fac0ca86368865 - (aosp-common/deprecated/android-3.4) input: evdev: Move wake_lock_destroy call
| | * de2550f07b5c008bfcbcac1be7e05df678f13db1 - (lineageos/stable/cm-13.0-ZNH5Y, lineageos/cm-14.0, lineageos/cm-13.0) fix infoleak in rtnetlink
| | * f2e110a650836272508eee426215ba52ca0d47c2 - (lineageos/stable/cm-13.0-ZNH0E) UPSTREAM: KEYS: Fix keyring ref leak in join_session_keyring()
| | * f3aa758d997877557afc249dfc45db452e585f6f - (aosp-mtk/android-mediatek-sprout-3.10-marshmallow-mr2) fix infoleak in rtnetlink
| | * 2d1e838d4629ab9a7b39c1da8052a0127e76826d - (aosp-mtk/android-mediatek-sprout-3.10-marshmallow-mr1) UPSTREAM: KEYS: Fix keyring ref leak in join_session_keyring()
| | * 4f750cefc34ed7fc0ba4ef8b72d28b7924c24c6e - (aosp-common/bcmdhd-3.10) net: wireless: bcmdhd: Use different structs for scan reporting
| | | * 78dd8a2878e3e7cf8d5fa998eea47a54bcb848b3 - (aosp-common/android-trusty-3.10) trusty-ipc: Add support for default Trusty IPC device
| |_|/  
|/| |   
| | | * 607b987e8a6237908118656ae31a4121596edbed - (lineageos/cm-12.1) defconfig: enable BFQ
| | | * 2421818c6f439702fce414128e1a85d230347326 - (aosp-mtk/android-mediatek-sprout-3.10-lollipop-mr1) ipv4: Missing sk_nulls_node_init() in ping_unhash().
| | | * f41c15f2c9a00489735036846ec7e474e52b14a6 - (stable/v3.10.57) Linux 3.10.57
| | |/  
* | / ac4ddb027996b6bd023b1659c96961c708f73c02 - (aosp-common/deprecated/android-3.10-adf) video: adf: expose adf_modeinfo_set_{name,vrefresh} to drivers
| |/  
|/|   
* | 8bb495e3f02401ee6f76d1b1d77f3ac9f079e376 - (mainline/v3.10) Linux 3.10
| | * 603890815aa034c946a95be6bbf1550f701ee093 - (lineageos/stable/cm-11.0-XNG3C, lineageos/cm-11.0) sprout: google why u break things?
| | * d53dd75c3ff77cac3f5be58fddfe660e94f94d64 - (HEAD -> neo/v3.4, aosp-mtk/android-mediatek-sprout-3.4-kitkat-mr2) mediatek: power: shutdown when > 60 degree c
| |/  
| | * ee398803c8edb87d756dc582a3670b64099f034b - (lineageos/cm-12.0) sprout: quiet down the magnetometer
| |/  
| * 3cebd7931a6f3007c3eb53942934772cc3b6ee08 - (stable/v3.4.67) Linux 3.4.67
|/  
* 76e10d158efb6d4516018846f60c2ab5501900bc - (mainline/v3.4) Linux 3.4
* a7827a2a60218b25f222b54f77ed38f57aebe08b - (aosp-common/deprecated/android-3.4-compat) Merge branch 'android-3.4' into android-3.4-compat
* be0e5c097fc206b863ce9fe6b3cfd6974b0110f4 - Btrfs: Initial checkin, basic working tree code
* 1da177e4c3f41524e886b7f1b8a0c1fc7321cac2 - Linux-2.6.12-rc2
```

```
$ git log --all --graph --decorate --oneline --simplify-by-decoration --pretty=format:'%C(auto)%H%Creset -%C(bold yellow)%d%Creset %s'
* 0ca4bf51323a447f8301fcc1ad51ed1b3188ea3f - (aosp-common/deprecated/android-3.10) net: Set sk_prot_creator when cloning sockets to the right proto
| * 40bb591cb6abaf540bf9a988e3fac0ca86368865 - (aosp-common/deprecated/android-3.4) input: evdev: Move wake_lock_destroy call
| | * de2550f07b5c008bfcbcac1be7e05df678f13db1 - (lineageos/stable/cm-13.0-ZNH5Y, lineageos/cm-14.0, lineageos/cm-13.0) fix infoleak in rtnetlink
| | * f2e110a650836272508eee426215ba52ca0d47c2 - (lineageos/stable/cm-13.0-ZNH0E) UPSTREAM: KEYS: Fix keyring ref leak in join_session_keyring()
| | | * f3aa758d997877557afc249dfc45db452e585f6f - (aosp-mtk/android-mediatek-sprout-3.10-marshmallow-mr2) fix infoleak in rtnetlink
| | | * 2d1e838d4629ab9a7b39c1da8052a0127e76826d - (aosp-mtk/android-mediatek-sprout-3.10-marshmallow-mr1) UPSTREAM: KEYS: Fix keyring ref leak in join_session_keyring()
| | |/  
| | | * 4f750cefc34ed7fc0ba4ef8b72d28b7924c24c6e - (aosp-common/bcmdhd-3.10) net: wireless: bcmdhd: Use different structs for scan reporting
| | | | * 78dd8a2878e3e7cf8d5fa998eea47a54bcb848b3 - (aosp-common/android-trusty-3.10) trusty-ipc: Add support for default Trusty IPC device
| |_|_|/  
|/| | |   
| | | | * 607b987e8a6237908118656ae31a4121596edbed - (lineageos/cm-12.1) defconfig: enable BFQ
| | | | * 2421818c6f439702fce414128e1a85d230347326 - (aosp-mtk/android-mediatek-sprout-3.10-lollipop-mr1) ipv4: Missing sk_nulls_node_init() in ping_unhash().
| | | |/  
| | |/|   
| | * | c7e883081a9f86b5b93192e59bdac4ffc49ae849 - Merge tag 'v3.10.57' into android-mediatek-sprout-3.10
| |/| | 
|/| | | 
| | * | f41c15f2c9a00489735036846ec7e474e52b14a6 - (stable/v3.10.57) Linux 3.10.57
| | |/  
* | / ac4ddb027996b6bd023b1659c96961c708f73c02 - (aosp-common/deprecated/android-3.10-adf) video: adf: expose adf_modeinfo_set_{name,vrefresh} to drivers
| |/  
|/|   
* | 8bb495e3f02401ee6f76d1b1d77f3ac9f079e376 - (mainline/v3.10) Linux 3.10
| | * 603890815aa034c946a95be6bbf1550f701ee093 - (lineageos/stable/cm-11.0-XNG3C, lineageos/cm-11.0) sprout: google why u break things?
| | *   5034a536686fe2c5be6f5adf3729fd6d91d885ff - Merge tag 'android-4.4.4_r5' into kernel
| | |\  
| | | * d53dd75c3ff77cac3f5be58fddfe660e94f94d64 - (HEAD -> neo/v3.4, aosp-mtk/android-mediatek-sprout-3.4-kitkat-mr2) mediatek: power: shutdown when > 60 degree c
| | |/  
| |/|   
| | * ee398803c8edb87d756dc582a3670b64099f034b - (lineageos/cm-12.0) sprout: quiet down the magnetometer
| |/  
| * 3cebd7931a6f3007c3eb53942934772cc3b6ee08 - (stable/v3.4.67) Linux 3.4.67
|/  
* 76e10d158efb6d4516018846f60c2ab5501900bc - (mainline/v3.4) Linux 3.4
| * a7827a2a60218b25f222b54f77ed38f57aebe08b - (aosp-common/deprecated/android-3.4-compat) Merge branch 'android-3.4' into android-3.4-compat
|/  
*   aef8755711a28bb0ecde7780ae6613fcb62cf6f7 - Merge Btrfs into fs/btrfs
|\  
| * be0e5c097fc206b863ce9fe6b3cfd6974b0110f4 - Btrfs: Initial checkin, basic working tree code
* 1da177e4c3f41524e886b7f1b8a0c1fc7321cac2 - Linux-2.6.12-rc2
```