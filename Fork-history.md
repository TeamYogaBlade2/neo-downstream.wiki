WIP

***

Analysis with 'Gemini 2.5 Flash'

# mainline (`mainline/v3.4`)

* **76e10d158efb6d4516018846f60c2ab5501900bc** - Linux 3.4

## stable (`stable/v3.4.67`)

from `76e10d158efb6d4516018846f60c2ab5501900bc` (Linux 3.4)

* **3cebd7931a6f3007c3eb53942934772cc3b6ee08** - Linux 3.4.67

### aosp-common (`deprecated/android-3.4-compat`)

from `76e10d158efb6d4516018846f60c2ab5501900bc` (Linux 3.4)

* **a7827a2a60218b25f222b54f77ed38f57aebe08b** - Merge branch 'android-3.4' into android-3.4-compat (※`--no-merges`によりログからは除外されますが、分岐点として記録)

### aosp-mtk (`android-mediatek-sprout-3.4-kitkat-mr2`)

from `3cebd7931a6f3007c3eb53942934772cc3b6ee08` (Linux 3.4.67)

* **d53dd75c3ff77cac3f5be58fddfe660e94f94d64** - mediatek: power: shutdown when > 60 degree c

#### lineageos (`cm-11.0`)

from `d53dd75c3ff77cac3f5be58fddfe660e94f94d64` (aosp-mtk/android-mediatek-sprout-3.4-kitkat-mr2)

* **603890815aa034c946a95be6bbf1550f701ee093** - sprout: google why u break things?

#### lineageos (`cm-12.0`)

from `3cebd7931a6f3007c3eb53942934772cc3b6ee08` (Linux 3.4.67)

* **ee398803c8edb87d756dc582a3670b64099f034b** - sprout: quiet down the magnetometer

## mainline (`mainline/v3.10`)

from `76e10d158efb6d4516018846f60c2ab5501900bc` (Linux 3.4)

* **8bb495e3f02401ee6f76d1b1d77f3ac9f079e376** - Linux 3.10

### aosp-common (`deprecated/android-3.10-adf`)

from `8bb495e3f02401ee6f76d1b1d77f3ac9f079e376` (Linux 3.10)

* **ac4ddb027996b6bd023b1659c96961c708f73c02** - video: adf: expose adf_modeinfo_set_{name,vrefresh} to drivers

#### stable (`stable/v3.10.57`)

from `ac4ddb027996b6bd023b1659c96961c708f73c02` (deprecated/android-3.10-adf) の親コミット

* **f41c15f2c9a00489735036846ec7e474e52b14a6** - Linux 3.10.57

##### aosp-mtk (`android-mediatek-sprout-3.10-lollipop-mr1`)

from `f41c15f2c9a00489735036846ec7e474e52b14a6` (Linux 3.10.57)

* **2421818c6f439702fce414128e1a85d230347326** - ipv4: Missing sk_nulls_node_init() in ping_unhash().

##### lineageos (`cm-12.1`)

from `f41c15f2c9a00489735036846ec7e474e52b14a6` (Linux 3.10.57)

* **607b987e8a6237908118656ae31a4121596edbed** - defconfig: enable BFQ

##### aosp-common (`android-trusty-3.10`)

from `f41c15f2c9a00489735036846ec7e474e52b14a6` (Linux 3.10.57)

* **78dd8a2878e3e7cf8d5fa998eea47a54bcb848b3** - trusty-ipc: Add support for default Trusty IPC device

### aosp-common (`bcmdhd-3.10`)

from `8bb495e3f02401ee6f76d1b1d77f3ac9f079e376` (Linux 3.10)

* **4f750cefc34ed7fc0ba4ef8b72d28b7924c24c6e** - net: wireless: bcmdhd: Use different structs for scan reporting

### aosp-mtk (`android-mediatek-sprout-3.10-marshmallow-mr1`)

from `4f750cefc34ed7fc0ba4ef8b72d28b7924c24c6e` の親コミット (Linux 3.10系)

* **2d1e838d4629ab9a7b39c1da8052a0127e76826d** - UPSTREAM: KEYS: Fix keyring ref leak in join_session_keyring()

#### aosp-mtk (`android-mediatek-sprout-3.10-marshmallow-mr2`)

from `2d1e838d4629ab9a7b39c1da8052a0127e76826d` (android-mediatek-sprout-3.10-marshmallow-mr1)

* **f3aa758d997877557afc249dfc45db452e585f6f** - fix infoleak in rtnetlink

### aosp-common (`deprecated/android-3.10`)

from `8bb495e3f02401ee6f76d1b1d77f3ac9f079e376` (Linux 3.10)

* **0ca4bf51323a447f8301fcc1ad51ed1b3188ea3f** - net: Set sk_prot_creator when cloning sockets to the right proto

#### lineageos (`cm-13.0-ZNH0E`)

from `0ca4bf51323a447f8301fcc1ad51ed1b3188ea3f` の親コミット (Linux 3.10系)

* **f2e110a650836272508eee426215ba52ca0d47c2** - UPSTREAM: KEYS: Fix keyring ref leak in join_session_keyring()

##### lineageos (`cm-13.0-ZNH5Y`, `cm-13.0`, `cm-14.0`)

from `f2e110a650836272508eee426215ba52ca0d47c2` (cm-13.0-ZNH0E)

* **de2550f07b5c008bfcbcac1be7e05df678f13db1** - fix infoleak in rtnetlink

***

```
neo-downstream.git$ git log --all --graph --decorate --oneline --simplify-by-decoration --pretty=format:'%C(auto)%H%Creset -%C(bold yellow)%d%Creset %s' --no-merges
* c68bcf077f196fc780e171b7d9c125ed38227ded - (origin/neo/v3.4, origin/HEAD) MT6589 Makefile: support module project
| * 0ca4bf51323a447f8301fcc1ad51ed1b3188ea3f - (origin/aosp-common/deprecated/android-3.10) net: Set sk_prot_creator when cloning sockets to the right proto
| | * 7c870eb4d576653789bdef84e9fdf4c873701d96 - (v/lineage-15.1, v/HEAD, origin/varunchitre15/lineage-15.1) defconfig: enable MEMCG and UID_SYS_STATS for Oreo(Go)
| | * bc443ce464de752ca14600bef4a6a0cff236b85e - (v/cm-14.0, origin/varunchitre15/cm-14.0) selinux: switch to permissive
| | * de2550f07b5c008bfcbcac1be7e05df678f13db1 - (origin/lineageos/stable/cm-13.0-ZNH5Y, origin/lineageos/cm-14.0, origin/lineageos/cm-13.0) fix infoleak in rtnetlink
| | * f2e110a650836272508eee426215ba52ca0d47c2 - (origin/lineageos/stable/cm-13.0-ZNH0E) UPSTREAM: KEYS: Fix keyring ref leak in join_session_keyring()
| | * 40bb591cb6abaf540bf9a988e3fac0ca86368865 - (origin/aosp-common/deprecated/android-3.4) input: evdev: Move wake_lock_destroy call
| | | * f3aa758d997877557afc249dfc45db452e585f6f - (origin/aosp-mtk/android-mediatek-sprout-3.10-marshmallow-mr2) fix infoleak in rtnetlink
| | | * 2d1e838d4629ab9a7b39c1da8052a0127e76826d - (origin/aosp-mtk/android-mediatek-sprout-3.10-marshmallow-mr1) UPSTREAM: KEYS: Fix keyring ref leak in join_session_keyring()
| | | * 4f750cefc34ed7fc0ba4ef8b72d28b7924c24c6e - (origin/aosp-common/bcmdhd-3.10) net: wireless: bcmdhd: Use different structs for scan reporting
| | | | * 78dd8a2878e3e7cf8d5fa998eea47a54bcb848b3 - (origin/aosp-common/android-trusty-3.10) trusty-ipc: Add support for default Trusty IPC device
| | |_|/  
| |/| |   
| | | | * bc1d0d0e35c969670e2d869001be944ad0c9c5e5 - (origin/downstream/aquaris-5) Version 2.2.0-20150612-1305 released
| | | | * 02a700c20645ca952049223e268f0c052cc9ef6c - Version 1.2.4-20131121-1500 released
| | | | * 607b987e8a6237908118656ae31a4121596edbed - (origin/lineageos/cm-12.1) defconfig: enable BFQ
| | | | * 2421818c6f439702fce414128e1a85d230347326 - (origin/aosp-mtk/android-mediatek-sprout-3.10-lollipop-mr1) ipv4: Missing sk_nulls_node_init() in ping_unhash().
| | | | * e25983275775d6cba8e3649e7c8855775cea2683 - (v/cm-12.1, origin/varunchitre15/cm-12.1) mt_hotplug: disable hotplug switching on suspend and resume
| | | | * f41c15f2c9a00489735036846ec7e474e52b14a6 - (origin/stable/v3.10.57) Linux 3.10.57
| | | |/  
| * | / ac4ddb027996b6bd023b1659c96961c708f73c02 - (origin/aosp-common/deprecated/android-3.10-adf) video: adf: expose adf_modeinfo_set_{name,vrefresh} to drivers
| | |/  
| |/|   
| * | 8bb495e3f02401ee6f76d1b1d77f3ac9f079e376 - (origin/mainline/v3.10) Linux 3.10
| | | * 603890815aa034c946a95be6bbf1550f701ee093 - (v/cm-11.0, origin/varunchitre15/cm-11.0, origin/lineageos/stable/cm-11.0-XNG3C, origin/lineageos/cm-11.0) sprout: google why u break things?
* | | d53dd75c3ff77cac3f5be58fddfe660e94f94d64 - (origin/aosp-mtk/android-mediatek-sprout-3.4-kitkat-mr2) mediatek: power: shutdown when > 60 degree c
| |/  
|/|   
| | * e0c4cbc36bb7ea7272ac7d1cd3b2ba65f2480c3a - (v/cm-12.0, origin/varunchitre15/cm-12.0) disable selinux temporarily
| | * ee398803c8edb87d756dc582a3670b64099f034b - (origin/lineageos/cm-12.0) sprout: quiet down the magnetometer
| | * a1f62d65d20de4994f0362313bdbeed921ae34ae - (v/android-4.4, origin/varunchitre15/android-4.4) derp
| |/  
|/|   
* | 3cebd7931a6f3007c3eb53942934772cc3b6ee08 - (origin/stable/v3.4.67) Linux 3.4.67
|/  
* 76e10d158efb6d4516018846f60c2ab5501900bc - (origin/mainline/v3.4) Linux 3.4
* a7827a2a60218b25f222b54f77ed38f57aebe08b - (origin/aosp-common/deprecated/android-3.4-compat) Merge branch 'android-3.4' into android-3.4-compat
* be0e5c097fc206b863ce9fe6b3cfd6974b0110f4 - Btrfs: Initial checkin, basic working tree code
* 1da177e4c3f41524e886b7f1b8a0c1fc7321cac2 - Linux-2.6.12-rc2
```

```
$ git log --all --graph --decorate --oneline --simplify-by-decoration --pretty=format:'%C(auto)%H%Creset -%C(bold yellow)%d%Creset %s'
* c68bcf077f196fc780e171b7d9c125ed38227ded - (origin/neo/v3.4, origin/HEAD) MT6589 Makefile: support module project
| * 0ca4bf51323a447f8301fcc1ad51ed1b3188ea3f - (origin/aosp-common/deprecated/android-3.10) net: Set sk_prot_creator when cloning sockets to the right proto
| | * 7c870eb4d576653789bdef84e9fdf4c873701d96 - (v/lineage-15.1, v/HEAD, origin/varunchitre15/lineage-15.1) defconfig: enable MEMCG and UID_SYS_STATS for Oreo(Go)
| | * bc443ce464de752ca14600bef4a6a0cff236b85e - (v/cm-14.0, origin/varunchitre15/cm-14.0) selinux: switch to permissive
| | * de2550f07b5c008bfcbcac1be7e05df678f13db1 - (origin/lineageos/stable/cm-13.0-ZNH5Y, origin/lineageos/cm-14.0, origin/lineageos/cm-13.0) fix infoleak in rtnetlink
| | * f2e110a650836272508eee426215ba52ca0d47c2 - (origin/lineageos/stable/cm-13.0-ZNH0E) UPSTREAM: KEYS: Fix keyring ref leak in join_session_keyring()
| | | * 40bb591cb6abaf540bf9a988e3fac0ca86368865 - (origin/aosp-common/deprecated/android-3.4) input: evdev: Move wake_lock_destroy call
| | | | * f3aa758d997877557afc249dfc45db452e585f6f - (origin/aosp-mtk/android-mediatek-sprout-3.10-marshmallow-mr2) fix infoleak in rtnetlink
| | | | * 2d1e838d4629ab9a7b39c1da8052a0127e76826d - (origin/aosp-mtk/android-mediatek-sprout-3.10-marshmallow-mr1) UPSTREAM: KEYS: Fix keyring ref leak in join_session_keyring()
| | | |/  
| | |/|   
| | | | * 4f750cefc34ed7fc0ba4ef8b72d28b7924c24c6e - (origin/aosp-common/bcmdhd-3.10) net: wireless: bcmdhd: Use different structs for scan reporting
| | | | | * 78dd8a2878e3e7cf8d5fa998eea47a54bcb848b3 - (origin/aosp-common/android-trusty-3.10) trusty-ipc: Add support for default Trusty IPC device
| | |_|_|/  
| |/| | |   
| | | | | * bc1d0d0e35c969670e2d869001be944ad0c9c5e5 - (origin/downstream/aquaris-5) Version 2.2.0-20150612-1305 released
| | | | | * 02a700c20645ca952049223e268f0c052cc9ef6c - Version 1.2.4-20131121-1500 released
| | | | | * 607b987e8a6237908118656ae31a4121596edbed - (origin/lineageos/cm-12.1) defconfig: enable BFQ
| | | | | * 2421818c6f439702fce414128e1a85d230347326 - (origin/aosp-mtk/android-mediatek-sprout-3.10-lollipop-mr1) ipv4: Missing sk_nulls_node_init() in ping_unhash().
| | | |_|/  
| | |/| |   
| | | | | * e25983275775d6cba8e3649e7c8855775cea2683 - (v/cm-12.1, origin/varunchitre15/cm-12.1) mt_hotplug: disable hotplug switching on suspend and resume
| | | |_|/  
| | |/| |   
| | * | | c7e883081a9f86b5b93192e59bdac4ffc49ae849 - Merge tag 'v3.10.57' into android-mediatek-sprout-3.10
| |/| | | 
| | * | | f41c15f2c9a00489735036846ec7e474e52b14a6 - (origin/stable/v3.10.57) Linux 3.10.57
| | | |/  
| | |/|   
| * / | ac4ddb027996b6bd023b1659c96961c708f73c02 - (origin/aosp-common/deprecated/android-3.10-adf) video: adf: expose adf_modeinfo_set_{name,vrefresh} to drivers
| |/ /  
| * | 8bb495e3f02401ee6f76d1b1d77f3ac9f079e376 - (origin/mainline/v3.10) Linux 3.10
| | | * 603890815aa034c946a95be6bbf1550f701ee093 - (v/cm-11.0, origin/varunchitre15/cm-11.0, origin/lineageos/stable/cm-11.0-XNG3C, origin/lineageos/cm-11.0) sprout: google why u break things?
| | | *   5034a536686fe2c5be6f5adf3729fd6d91d885ff - Merge tag 'android-4.4.4_r5' into kernel
| | | |\  
| |_|_|/  
|/| | |   
* | | | d53dd75c3ff77cac3f5be58fddfe660e94f94d64 - (origin/aosp-mtk/android-mediatek-sprout-3.4-kitkat-mr2) mediatek: power: shutdown when > 60 degree c
| |/ /  
|/| |   
| | | * e0c4cbc36bb7ea7272ac7d1cd3b2ba65f2480c3a - (v/cm-12.0, origin/varunchitre15/cm-12.0) disable selinux temporarily
| | |/  
| | * ee398803c8edb87d756dc582a3670b64099f034b - (origin/lineageos/cm-12.0) sprout: quiet down the magnetometer
| | * a1f62d65d20de4994f0362313bdbeed921ae34ae - (v/android-4.4, origin/varunchitre15/android-4.4) derp
| |/  
|/|   
* | 3cebd7931a6f3007c3eb53942934772cc3b6ee08 - (origin/stable/v3.4.67) Linux 3.4.67
|/  
* 76e10d158efb6d4516018846f60c2ab5501900bc - (origin/mainline/v3.4) Linux 3.4
| * a7827a2a60218b25f222b54f77ed38f57aebe08b - (origin/aosp-common/deprecated/android-3.4-compat) Merge branch 'android-3.4' into android-3.4-compat
|/  
*   aef8755711a28bb0ecde7780ae6613fcb62cf6f7 - Merge Btrfs into fs/btrfs
|\  
| * be0e5c097fc206b863ce9fe6b3cfd6974b0110f4 - Btrfs: Initial checkin, basic working tree code
* 1da177e4c3f41524e886b7f1b8a0c1fc7321cac2 - Linux-2.6.12-rc2
```